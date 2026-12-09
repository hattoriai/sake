# Authorization

Sake's authorization server makes your Phoenix (or Plug) app itself the
OAuth 2.1 authorization server for its own MCP endpoint: your login, your
users, no third-party identity provider. See `guides/quickstart.md` for the
five-step setup; this guide is the flow end to end, and the pieces you can
replace or extend. An app that already has an authorization server keeps
it, and Sake only checks its tokens: see `guides/external_auth.md`.

## The flow, as a person sees it

1. A client (Claude Code, Claude Desktop, a custom agent) is pointed at
   your MCP endpoint. It gets a 401 with a `WWW-Authenticate` header
   naming the endpoint's metadata URL.
2. The client fetches `/.well-known/oauth-protected-resource/...` and then
   the authorization server's own `/.well-known/oauth-authorization-server`
   (served by `Sake.Auth.WellKnown`), learning the authorize/token URLs and
   the scopes your servers declare.
3. The client registers itself — dynamically (see DCR below), or by
   presenting a Client ID Metadata Document — and opens the authorize URL
   in a browser.
4. The person must be signed in. `Sake.Auth.Authorize` reads the
   principal through your `Sake.Auth.Subject` module; for a signed-out
   person it answers a 401 page ("Sign in first"). To send the person to
   your login page instead, put your own plug in front of the route — the
   generated `require_authenticated_user` plug in a Phoenix app does
   exactly that, and returns the person to the authorize URL after login.
   A subject module that defines `authorize_resource?/2` may refuse the
   endpoint the client asked for (see `guides/tenants.md`); the client
   then gets `access_denied`.
5. The consent page (`Sake.Auth.Consent.Default`, or your own) shows the
   client's name, the endpoint URL (the resource) and the scopes it asked
   for, narrowed to those the person may hold when the subject module
   defines `scopes_for/2` (below). Approving redirects back to
   the client with an authorization code.
6. The client exchanges the code (with its PKCE verifier) for an access
   token and a refresh token at `/oauth/token`.
7. The access token goes with every MCP request from then on — bound to
   a key the client holds, when the client uses DPoP (below), or as a
   bearer token — and the refresh token gets a new pair when the access
   token expires.

## Who may hold which scopes

A client asks for scopes, and with no `scope` parameter it asks for
every scope the servers declare (Claude Code does). Without more, Sake
grants what was asked: anyone `authorize_resource?/2` lets through gets
every scope, a viewer `issues:write` as much as an admin. Define
`scopes_for/2` on the subject module to say which scopes each person may
hold for an endpoint URL, as a list or `:all`:

```elixir
defmodule MyApp.MCP.Subject do
  @behaviour Sake.Auth.Subject
  # from_conn/1, id/1, fetch/1, display/1 as in the quickstart

  # Only staff may connect at all.
  @impl true
  def authorize_resource?(user, _resource), do: user.role in [:admin, :analyst]

  # Analysts read; admins also write.
  @impl true
  def scopes_for(%{role: :admin}, _resource), do: :all
  def scopes_for(%{role: :analyst}, _resource), do: ["reports:read"]
end
```

Sake then narrows the scopes everywhere a grant is made or used:

- **Authorize**: the consent page shows, and the code carries, only
  the requested scopes the person may hold. A request left with none of
  its scopes is refused with `access_denied` ("You may not hold any of
  the requested scopes").
- **Machine clients and JWT grants**: the token gets only the scopes its
  principal (`client_principal/1`, `assertion_principal/2`) may hold, or
  `invalid_scope` when none is left.
- **Refresh**: the grant is renewed with only the scopes the person may
  still hold; with none left, the refresh fails with `invalid_grant` and
  the grant is revoked, as for a person `authorize_resource?/2` refuses.
- **Every request**: the token's scopes are narrowed to those of the
  principal `fetch/1` has just loaded, before any component is listed or
  called. An admin demoted to analyst stops seeing write tools at once,
  not when the access token expires. A wider role never adds a scope the
  token was not granted: that takes a new authorization.

`scopes_for/2` runs on every request, as `fetch/1` does, so keep it a
lookup on the principal you already loaded. Anything it returns other
than a list or `:all` holds no scope. The tokens of an external
authorization server (`guides/external_auth.md`) are not narrowed: their
scopes are that server's to grant. A remembered consent covers the
narrowed scopes, so a person promoted later is asked again for the
scopes now within reach.

## The three client kinds

A `Sake.Auth.Client` comes from one of three places (`kind:` records
which):

- **Client ID Metadata Document (CIMD)** — the client's `client_id` is an
  HTTPS URL; Sake downloads the JSON document there and
  builds a client from it, caching the result for its `max-age` (clamped
  to one minute–one day). No registration step at all.
- **Dynamically registered (DCR)** — `POST /oauth/register`
  (RFC 7591) creates a public client from a JSON body;
  put a rate limit in front of it, since it is unauthenticated by design.
- **Host-registered** — your own code calls `Sake.Auth.Clients.create/2`
  for a CLI or a partner integration you control; `confidential: true`
  returns a client secret once, for a client that can keep one. Machine
  clients and the clients that present JWT grants (below) are
  host-registered too.

## Devices and CLIs without a browser (the device grant)

A CLI on a server over SSH, a headless agent or a device with no browser
cannot open the authorize URL, nor receive a redirect. With the device
authorization grant (RFC 8628) it shows the person a short code instead,
and the person enters it on any device where they can sign in to your
app: their laptop, their phone.

It is off by default. Turn it on in the auth config, and mount the
verification page inside the signed-in pipeline, like the authorize
endpoint:

```elixir
{Sake,
 auth: [
   # ...
   device: true  # or [expires_in: 600, interval: 5], the defaults
 ]}
```

`sake_oauth_authorize()` mounts `GET` and `POST /oauth/device` (the
verification page, `Sake.Auth.DeviceVerification`) next to
`/oauth/authorize`, and `sake_oauth_api()` (or `Sake.Auth.RouterPlug`)
mounts `POST /oauth/device_authorization`. A Plug host mounts
`Sake.Auth.DeviceVerification` itself at `/oauth/device`, behind its
session and login plugs. Without `device:` all three answer 404, and the
metadata says nothing about them.

The flow:

1. The client authenticates at `/oauth/device_authorization` as it would
   at `/oauth/token`, with the scopes and the resource it wants (the same
   rules as an authorization request: the client must be registered for
   the `urn:ietf:params:oauth:grant-type:device_code` grant). It gets a
   device code, a user code like `BDFK-QRTX`, the verification URL
   (`/oauth/device`), the same URL with the code in it
   (`verification_uri_complete`, for a link or a QR code), how long they
   last (`expires_in`) and how often it may poll (`interval`).
2. It shows the person the code and the URL, and polls `/oauth/token`
   with the device code. Until the person decides, the answer is
   `authorization_pending`; a client that polls faster than `interval`
   gets `slow_down`.
3. The person opens the URL, signs in, and enters the code (prefilled
   from `verification_uri_complete`). The consent page follows, with the
   code on it to compare with the one the device shows. It runs through
   the same decision as the authorize endpoint: `authorize_resource?/2`
   may refuse the endpoint, `scopes_for/2` narrows the scopes, and the
   approval is remembered as a consent. A remembered consent does not
   skip the page here: nothing ties a device request to the client the
   way a redirect URI does, and whoever started it may have sent the
   code to someone else to approve.
4. On approval the next poll gets the tokens, once, bound to the DPoP key
   of that token request when there is one. The device code is then
   spent: used again, it revokes every token issued for it, as a
   replayed authorization code does. A denial answers `access_denied`,
   and a code past `expires_in` `expired_token`.

The user code is 8 characters from an alphabet of 20 consonants with no
look-alikes (RFC 8628 §6.1), and the page ignores case, spaces and the
dash. That is about 34 bits, so the page lets each signed-in person enter
five codes a minute, and says nothing about a refused code but that it is
not valid (unknown, expired and already decided read the same). Both
codes are stored hashed: the device code as codes and tokens are, the
user code with an HMAC keyed by the Sake secret, which `device:` needs.
The page's two forms carry a signed blob bound to the person, and the
host's CSRF token, as the consent form does.

A client registers for the grant dynamically with `grant_types:
["urn:ietf:params:oauth:grant-type:device_code", "refresh_token"]` and
no redirect URI, or you register one with `Sake.Auth.Clients.create/2`
and the same `grant_types:`. `Sake.Client` does it all with `grant:
:device` (see `guides/client.md`).

## Pushed authorization requests (PAR)

In the code flow the authorization request travels in the browser's
address bar: anything along the way can read it, and anyone can start
one with a client's `client_id`. With pushed authorization requests (RFC
9126) the client sends the request straight to the authorization server,
authenticated, and the browser carries only a `request_uri` that stands
for it. The parameters cannot be tampered with or leak on the way, and
only the client itself can start a request. Enterprise security reviews
ask for it, and FAPI 2.0 requires it.

It is off by default:

```elixir
{Sake,
 auth: [
   # ...
   par: true  # or [required: true, expires_in: 60]
 ]}
```

`sake_oauth_api()` (or `Sake.Auth.RouterPlug`) mounts `POST /oauth/par`.
Without `par:` it answers 404, the metadata says nothing of it, and the
authorize endpoint treats a `request_uri` as any parameter it does not
know.

The flow:

1. The client posts its authorization request (`response_type`,
   `redirect_uri`, `code_challenge`, `scope`, `resource`, `state`...) to
   `/oauth/par`, authenticated as at `/oauth/token`: a confidential
   client with its secret or its key, a public client with its
   `client_id` (RFC 9126 §2.1). The request is validated exactly as the
   authorize endpoint would validate it, and refused with the same
   errors, as JSON. A pushed request may not carry a `request_uri`
   itself, and Sake takes no request objects (`request_not_supported`).
2. It gets `201` with a `request_uri`
   (`urn:ietf:params:oauth:request_uri:` and 32 random bytes) and
   `expires_in` (60 seconds by default). The request is stored by the
   hash of its `request_uri`, never the `request_uri` itself.
3. It opens `/oauth/authorize?client_id=…&request_uri=…`. The authorize
   endpoint takes the pushed request, once: every other query parameter
   is ignored, and `client_id` must name the client that pushed it. From
   there the flow is the one of a request sent directly: the person's
   resource and scopes, the consent page or a remembered consent, the
   code. A `request_uri` that is unknown, expired, already used or
   another client's gets an error page, never a redirect. The
   `request_uri` is spent when the page shows: the consent form carries
   the request itself, so approving and denying work as before, but a
   reload of the page shows the error, and the client has to push again.
   A person not signed in yet is asked to sign in first without spending
   it.

`required: true` makes it the only way in: the authorize endpoint sends
any request that was not pushed back to the client's redirect URI with
`invalid_request`, and the metadata says
`require_pushed_authorization_requests: true`. A single client can ask
for the same (RFC 9126 §6) with `require_pushed_authorization_requests:
true` in its dynamic registration, its Client ID Metadata Document, or
`Sake.Auth.Clients.create/2`; with `par:` off the field is not enforced,
since nothing could satisfy it.

**DPoP.** A push with a DPoP proof (made for `POST /oauth/par`) records
the thumbprint of the proof's key, and so does a `dpop_jkt` parameter
(RFC 9449 §10), on a push or on a request sent directly; both at once
must name the same key, or the push is refused with
`invalid_dpop_proof`. The code is bound to that key: the token request
that redeems it must carry a proof made with it, or gets
`invalid_grant` (and the code is spent, as on a wrong `code_verifier`).
With `dpop: [nonce: true]` the push endpoint asks for a nonce as the
token endpoint does. Without DPoP the proof and `dpop_jkt` are ignored.

`Sake.Client` pushes its requests to any server whose metadata lists the
endpoint (see `guides/client.md`).

## Step-up authentication: MFA for a dangerous tool

Scopes say what a token may do; they say nothing of how the person
behind it signed in. Some tools need more than a session someone left
open: "`delete_repo` only with MFA in the last five minutes". RFC 9470
gives the resource a challenge for exactly that, and the client a way to
answer it: have the person sign in again, as asked, and get a new token.

Declare it on the tool (or a resource, or a prompt):

```elixir
defmodule MyApp.MCP.DeleteRepo do
  use Sake.Tool,
    name: "delete_repo",
    description: "Delete a repository",
    scope: "repos:admin",
    annotations: [destructive: true],
    authentication: [acr: ["mfa"], max_age: 300]

  arg :name, :string, required: true

  @impl true
  def execute(%{name: name}, ctx), do: MyApp.Repos.delete(ctx.scope, name)
end
```

`acr:` lists the authentication context classes (any one will do), and
`max_age:` how many seconds ago the person may have signed in; either is
optional. `use Sake.Server, authentication: [...]` sets one for every
component of the server, its mounted servers' included (an `acr` must
then be among both lists, the shorter `max_age` wins), and a requirement
that depends on the arguments ("transfers over 1,000 need MFA") is a
middleware's, with `Sake.Middleware.require_authentication/2` (see
`guides/middleware.md`).

Sake does not sign anyone in, and does not run MFA: your login does. Two
optional callbacks on the subject module tell Sake how it went, and send
the person back to it:

```elixir
defmodule MyAppWeb.MCPSubject do
  @behaviour Sake.Auth.Subject
  # from_conn/1, id/1, fetch/1, display/1 as before.

  # How and when the person of this session signed in: your login puts
  # it in the session (`"mfa"` after the second factor, `"pwd"` after a
  # password alone).
  @impl true
  def authentication(conn) do
    auth_time = Plug.Conn.get_session(conn, :auth_time)

    %{
      acr: Plug.Conn.get_session(conn, :acr),
      auth_time: auth_time && DateTime.from_unix!(auth_time)
    }
  end

  # Sign in again, or do MFA, and come back here.
  @impl true
  def reauthenticate(conn, %{acr_values: acr_values, max_age: _max_age}) do
    return_to = conn.request_path <> "?" <> conn.query_string
    step = if "mfa" in acr_values, do: "mfa", else: "password"

    conn
    |> Phoenix.Controller.redirect(to: ~p"/users/reauthenticate?#{[step: step, return_to: return_to]}")
    |> Plug.Conn.halt()
  end
end
```

What happens:

1. The client calls `delete_repo` with a token whose person signed in
   with a password an hour ago. The endpoint answers 401 with RFC 9470's
   challenge, in the token's scheme (`Bearer` or `DPoP`):

   ```
   WWW-Authenticate: Bearer error="insufficient_user_authentication",
     error_description="A different authentication level is required",
     acr_values="mfa", max_age="300",
     resource_metadata="https://app.example.com/.well-known/oauth-protected-resource/mcp"
   ```

   The description says "More recent authentication is required" when
   only the sign-in's age falls short. A token that lacks the tool's
   scopes as well gets this challenge, with their `scope` added, so that
   one new grant covers both; a token whose sign-in meets the
   requirement and lacks scopes gets the usual 403 `insufficient_scope`.
2. The client runs the person's grant again with `acr_values=mfa` and
   `max_age=300` (`Sake.Client` does, see `guides/client.md`): on the
   authorize endpoint, in a pushed request, or at the device
   authorization endpoint. All three take both parameters through the
   same validation: `acr_values` is space-separated, `max_age` a
   non-negative integer in seconds (anything else is `invalid_request`).
3. Before anything is decided, the authorize endpoint (or the device
   verification page, once the person enters the code) asks
   `authentication/1`. When the `acr` is not one of `acr_values`, or
   `auth_time` is older than `max_age` (an unknown one meets neither), it
   calls `reauthenticate/2`; the person signs in with MFA and comes back
   to the same URL, where it is asked again. A pushed request is kept
   for the return until it expires; the device page passes a conn whose
   query string is `user_code=…`, so coming back shows the code filled
   in, and the grant waits meanwhile.
4. The consent page (or a remembered consent), and the code, which
   carries the `acr` and `auth_time` of the approval into the tokens.
   The client's retry is served.

A refresh keeps the tokens' `acr` and `auth_time`: a refresh is no new
sign-in, so `max_age: 300` means five minutes after the person signed
in, however often the client refreshes. A machine client's token (client
credentials, a JWT grant) has neither, and never meets a requirement.

Without `authentication/1`, Sake knows nothing of how anyone signed in,
and no requirement is ever met. Without `reauthenticate/2`, the authorize
endpoint and the device page answer an unmet request with an error page,
"Sign in again to continue". **Make sure the sign-in you send the person
to can meet what it was asked**, and comes back to the URL: coming back
still short of it calls `reauthenticate/2` again, which, if your login
cannot do MFA, sends them round for ever.

`max_age: 0` (OpenID Connect's "sign in again now") cannot be met to the
second, since the person signs in, comes back and the token is used some
seconds later: Sake takes it as a sign-in within the last 60 seconds,
on the authorization server and the resource alike.

`acr_values: ["pwd", "mfa"]` in the auth config lists the classes your
login offers. The metadata then says `acr_values_supported`, a request's
`acr_values` are narrowed to those, and a request that names none of
them is refused with `invalid_request` (the token it would get could not
do what the client wants). Without it, any value is taken as it comes,
and it is your `authentication/1` and `reauthenticate/2` that give it a
meaning.

An external authorization server's tokens carry the same in their `acr`
and `auth_time` claims; see `guides/external_auth.md`.

## OpenID Connect: who signed in

An access token from Sake is opaque: a client can use it, but cannot
read who signed in. With OpenID Connect on, a client that asks for the
`openid` scope also gets an ID token, a JWT your app signs that names
the person, and may ask the userinfo endpoint for their name and email
address. A client or an agent then knows whose tools it is calling, and
other apps can use your login as their sign-in ("Sign in with
MyApp"). Implicit and hybrid flows, `prompt`, `display`, request
objects and logout are not supported.

It needs the optional `jose` package and the keys the ID tokens are
signed with:

```elixir
{Sake,
 auth: [
   ...,
   openid: true,
   signing_keys: [
     [kid: "2026-10", pem: System.fetch_env!("OIDC_SIGNING_KEY")]
   ]
 ]}
```

Each key is a PEM private key with a `kid` of its own: RSA of 2048 bits
or more (signing RS256, which every OpenID Connect client takes), P-256
(ES256) or P-384 (ES384). Prefer RSA of 3072 bits or P-384: since the
NSA's advisory of December 2026, 2048-bit RSA and P-256 are no longer
the classical keys it recommends. RSA of 3072 bits keeps RS256, so every
client still takes it:

```sh
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384
```

To move an existing deployment, add the new key first and keep the old
one until its ID tokens have expired (rotation, below). Sake raises when it starts with
`openid:` but no key or no `jose`, with a key it cannot read, or with
two keys of the same `kid`. `openid: [id_token_ttl: 300]` sets how long
an ID token lasts, in seconds (the access token's lifetime by default).

The first key signs; every key is published at `GET /oauth/jwks`, the
metadata's `jwks_uri`, as public keys only. To rotate, put the new key
first and keep the old one second until the ID tokens it signed have
expired (and clients have refetched the set: it is cached for five
minutes), then drop it.

### The scopes

`openid`, `profile` and `email` are the authorization server's own
scopes: no server declares them, the authorization server metadata
lists them in `scopes_supported` (the protected resource metadata does
not), and a request without `scope` does not get them. The consent page
shows them as any other ("Know who you are", "See your name and
profile", "See your email address"), and your `scopes_for/2` applies to
them as well: a `scopes_for/2` that returns a list withholds them unless
the list names them, so a host decides who may share their identity
with which client. The client credentials and JWT bearer grants cannot
ask for them: they have no person signing in at the browser.

### The ID token

A grant whose scopes include `openid` (the authorization code, from the
authorize endpoint or a pushed request, the device code, and each
refresh) gets an `id_token` next to the access token:

| claim | value |
| --- | --- |
| `iss` | the issuer |
| `sub` | the person's `id/1` |
| `aud`, `azp` | the client's `client_id` |
| `iat`, `exp` | now, and `id_token_ttl` later |
| `auth_time`, `acr` | how the person signed in, from `authentication/1`, when known |
| `nonce` | the authorization request's, when it sent one |
| `at_hash` | the left half of the SHA-256 (SHA-384 for ES384) of the access token |

Its header names the key (`kid`) and says `typ: JWT`. A refresh issues a
new ID token with the original `auth_time` and `acr`, since a refresh is
no new sign-in, and no `nonce`; so does the device flow, which has no
nonce at all. The authorize endpoint takes a `nonce` of at most 512
bytes (`invalid_request` otherwise) and keeps it on the code.

### Claims and the userinfo endpoint

The ID token says who, not what they are called. The person's profile
and address come from the optional `claims/2` callback on the subject
module, for the scopes the token holds; Sake never reads your user
schema, so what it returns is all a client learns:

```elixir
defmodule MyApp.MCP.Subject do
  @behaviour Sake.Auth.Subject
  # from_conn/1, id/1, fetch/1, display/1 as in the quickstart

  @impl true
  def claims(user, scopes) do
    profile =
      if "profile" in scopes,
        do: %{"name" => user.name, "preferred_username" => user.handle, "locale" => user.locale},
        else: %{}

    email =
      if "email" in scopes,
        do: %{"email" => user.email, "email_verified" => user.confirmed_at != nil},
        else: %{}

    Map.merge(profile, email)
  end
end
```

Without it, a client learns `sub` alone. `GET` or `POST /oauth/userinfo`
returns `sub` and these claims, read with `fetch/1` and narrowed by
`scopes_for/2` at each request, for a token sent with the Bearer or the
DPoP scheme (a DPoP proof names the userinfo URL), as at the MCP
endpoint. Sake's access tokens are bound to a resource, the MCP endpoint
they were issued for; the userinfo endpoint is the exception, and takes
any token of Sake's that holds `openid`, whatever its resource, so that
a client that signed a person in for an MCP endpoint can ask who they
are with the token it has. A token without `openid` gets a 403
`insufficient_scope`. The refusals are OAuth errors (RFC 6750): the
`WWW-Authenticate` challenge, and a JSON body with `error` and
`error_description`, not the JSON-RPC error of an MCP endpoint.

A client that only signs people in has no MCP endpoint to name: a
request for `openid` may name the userinfo URL as its `resource`, and
one that names none, where `resources:` does not pick one (more than a
single fixed path), gets a token for the userinfo endpoint. Your
`authorize_resource?/2` and `scopes_for/2` are asked with that URL.

### Discovery

`/.well-known/openid-configuration` (served by `Sake.Auth.WellKnown`,
404 without `openid:`) is the authorization server metadata with
`userinfo_endpoint`, `subject_types_supported` (`public`: every client
sees the same `sub`), `id_token_signing_alg_values_supported` (the
algorithms of your keys) and `claims_supported`; the authorization
server metadata itself gains `jwks_uri`. Mount the JWKS and userinfo
endpoints with `sake_oauth_api()` (or `Sake.Auth.RouterPlug`): they
need no session. `Sake.Client` verifies the ID token with `auth:
[openid: true]` (see `guides/client.md`).

## Machine clients (client credentials)

A service that calls your endpoint as itself — a nightly job, a CI
pipeline, another backend — has no person to send to a consent page. It
uses the client credentials grant (the
`io.modelcontextprotocol/oauth-client-credentials` extension): it
authenticates at `/oauth/token` and gets an access token for itself.

You register such a client yourself; dynamic registration never creates
one, since anyone may call it, and the extension asks for credentials
established out of band:

```elixir
# With a secret, returned once:
{:ok, client, secret} =
  Sake.Auth.Clients.create(config, %{
    name: "Nightly report",
    grant_types: ["client_credentials"],
    confidential: true,
    scopes: ["reports:read"]
  })

# Or with the client's public keys (private_key_jwt, RFC 7523 §2.2): the
# client signs a short-lived JWT for each token request, and no secret
# exists to leak.
{:ok, client, nil} =
  Sake.Auth.Clients.create(config, %{
    name: "Nightly report",
    grant_types: ["client_credentials"],
    jwks: %{"keys" => [public_jwk]},       # or jwks_uri: "https://..."
    scopes: ["reports:read"]
  })
```

A machine client needs no redirect URI. Keys need the optional `jose`
dependency (`{:jose, "~> 1.11"}`); a secret does not. An assertion that
claims to stay valid for more than five minutes is refused; a client
that signs for longer needs `max_assertion_lifetime:` (in seconds) in
the auth config.

The grant is offered only when your subject module defines
`client_principal/1`, which names the principal the client acts as (or
returns `:error` to refuse it). It is called when the token is issued
and again on every request the token makes, as `fetch/1` is for a
person, so a client you cut off stops at once:

```elixir
@impl true
def client_principal(%Sake.Auth.Client{id: id}), do: MyApp.Integrations.fetch_service_account(id)
```

The token has no subject: `ctx.token.subject_id` is `nil` and
`ctx.token.client_id` names the client, so a tool can tell a machine
from a person. Its scopes are the ones asked for (all the servers'
scopes by default), narrowed to the client's `scopes:`; a request for
nothing the client may have gets `invalid_scope`. The `resource`
parameter names the endpoint, as for any token. There is no refresh
token (RFC 6749 §4.4.3): the client asks again with its credentials. A
public client is refused (`unauthorized_client`), whatever it lists in
its `grant_types`.

## Trusted issuers: enterprise identity providers and workloads

The JWT bearer grant (`urn:ietf:params:oauth:grant-type:jwt-bearer`,
RFC 7523) issues a token for a JWT that an issuer you trust signed:

- **Enterprise-managed authorization** (the
  `io.modelcontextprotocol/enterprise-managed-authorization` extension).
  The company's identity provider (Okta, Entra ID, ...) decides which of
  its people may use which client with your server. The client exchanges
  the person's single sign-on ID token at the identity provider for an
  Identity Assertion JWT Authorization Grant (ID-JAG), and presents it
  here; the person never sees a consent page. A client whose single
  sign-on is SAML first trades the SAML assertion for a refresh token
  at the identity provider, then that for the ID-JAG; nothing changes
  here, where an ID-JAG arrives either way.
- **Workload identity.** A CI system, a cloud or Kubernetes gives each
  workload a signed JWT naming it; the workload presents that JWT and
  needs no secret of its own.

```elixir
{Sake,
 auth: [
   ...,
   trusted_issuers: [
     [issuer: "https://acme.okta.com", clients: [agent_client_id]],
     [
       issuer: "https://token.actions.githubusercontent.com",
       profile: :workload,
       audiences: ["https://mcp.example.com"],
       scopes: ["issues:read"],
       clients: [ci_client_id]
     ]
   ]
 ]}
```

See `Sake.Auth.TrustedIssuer` for every option. The issuer's keys come
from `jwks:` or `jwks_uri:`, or else from the `jwks_uri` of its OpenID
Connect (or RFC 8414) metadata; they are cached, and fetched again for a
key ID the cache does not know, at most once a minute. A client presents
an issuer's grants only when the issuer's `clients:` names it and its
own `grant_types` include the JWT bearer grant; it authenticates as it
would for any grant (a public client by its `client_id`).

An ID-JAG (`profile: :id_jag`, the default) is accepted when it is typed
`oauth-id-jag+jwt`, signed by the issuer, issued for this authorization
server (`aud` is your issuer or token endpoint URL, unless `audiences:`
says otherwise), unexpired, issued to the very client presenting it
(`client_id`), for one of your endpoints (`resource`, when present), and
not seen before (`jti`). Its `scope` limits the token's. A workload
token (`profile: :workload`) needs only `sub`, the audience and an
expiry, and is single use when it has a `jti`. Neither may stay valid
for longer than the issuer's `max_lifetime:` from when it is presented:
five minutes for an ID-JAG and an hour for a workload token by default,
which is also how long a workload token without a `jti` can be
presented again.

Your subject module's `assertion_principal/2` maps the verified claims
to an account, or refuses with `:error`; Sake will not start with
`trusted_issuers:` and without it (nor without `jose`):

```elixir
@impl true
def assertion_principal(%{"email" => email}, %Sake.Auth.TrustedIssuer{issuer: "https://acme.okta.com"}),
  do: MyApp.Accounts.fetch_user_by_email(email)

def assertion_principal(%{"sub" => "repo:acme/app:" <> _}, %{profile: :workload}),
  do: MyApp.Accounts.fetch_service_account("ci")

def assertion_principal(_claims, _issuer), do: :error
```

Map only claims the issuer vouches for (an identity provider's
`email` is only as good as its own verification of it), and for a
multi-tenant identity provider, check the tenant too. The token's
subject is the account's `id/1`, and `authorize_resource?/2` applies as
for a person. No refresh token is issued: when the token expires, the
client goes back to the identity provider for a new grant, so a person
removed from the directory loses access within one access token
lifetime.

## The extensions in the MCP capabilities

An endpoint with `auth: true` advertises the extensions whose grants
its authorization server offers, in the `extensions` of its
capabilities (`server/discover`, and the `initialize` result on the
legacy revisions), next to the server's own:
`io.modelcontextprotocol/oauth-client-credentials` when your subject
module defines `client_principal/1`, and
`io.modelcontextprotocol/enterprise-managed-authorization` when a
trusted issuer has `profile: :id_jag`. Each has an empty settings
object (`Sake.Protocol.auth_extension/1` gives each identifier). A
workload's JWT grant and DPoP have no extension identifier; the
authorization server's metadata is where a client learns of them.

Nothing depends on the declaration, since the grants happen at the
token endpoint before any MCP request; it lets a host see what the
server takes. The same server on an endpoint without `auth:` advertises
neither. A mounted server is advertised by the endpoint that serves
it, and a proxy's upstream authorization is the upstream's own.

## DPoP: tokens bound to the client's key

A bearer token works for whoever holds it: one that leaks from a log, a
proxy or a compromised machine can be used anywhere until it expires.
With DPoP (RFC 9449, SEP-1932) the client holds a private key, and
every token is bound to it; whoever steals the token without the key
gets nothing.

It is on by default when the optional `jose` dependency is there, and
costs a client that does not use it nothing:

- **Asking for a bound token.** A token request with a `DPoP` header (a
  proof: a short JWT signed with the client's key, carrying the public
  key, the request's method and URL, a unique `jti` and the time) gets
  tokens bound to that key: `token_type` is `DPoP` and the access token
  record keeps the key's RFC 7638 thumbprint (its `cnf.jkt`). Every
  grant does this: the authorization code, refresh, client credentials
  and JWT bearer grants. A request without a proof gets a bearer token
  as before.
- **Refreshing.** A public client's refresh token is bound to the key
  too, so a refresh needs a proof with that same key. A confidential
  client's refresh token is already bound to its credentials, and each
  refresh binds the new access token to whichever key its proof shows
  (RFC 9449 §5).
- **Using the token.** The MCP endpoint takes a bound token only with
  `Authorization: DPoP <token>` and a fresh proof for that request,
  signed with the bound key and carrying the token's hash (`ath`). The
  same token sent as `Bearer`, a proof made for another method or URL,
  for another token or with another key, one older than five minutes,
  and a proof seen before (the `jti`, kept per key for as long as the
  proof would be accepted) are all refused with a 401.
- **Challenges.** A 401 carries two `WWW-Authenticate` challenges: the
  `Bearer` one as before, and a `DPoP` one with the accepted algorithms
  (`algs`). The one for the scheme the request used comes first, with
  the error: `invalid_token`, `invalid_dpop_proof` or `use_dpop_nonce`.
  A 403 for missing scopes uses the scheme the token came with, so a
  client steps up with DPoP as it would with a bearer token.

```elixir
auth: [
  ...,
  dpop: true,                # the default: DPoP when jose is loaded
  dpop: [nonce: true],       # require a server nonce in every proof
  dpop: [required: true],    # DPoP-bound tokens only (combines with nonce:)
  dpop: false                # bearer tokens only; the DPoP scheme is refused
]
```

**DPoP required.** With `required: true` the server deals in bound
tokens only:

- the token endpoint refuses a request without a proof, on every grant,
  with `invalid_dpop_proof` (before a code or a refresh token is spent);
- the MCP endpoint refuses the `Bearer` scheme, even for an unbound token
  it issued itself, and its 401 carries the `DPoP` challenge alone: a
  challenge names a scheme the server would accept;
- the protected resource metadata says `dpop_bound_access_tokens_required:
  true` (RFC 9728 §2), so a client knows before it asks for a token.

Turning it on is a cut-over: every bearer token issued before stops
working at once, and their clients must authorize again (with DPoP).
Clients that cannot use DPoP cannot use the server at all; Sake's own
client stops with `{:dpop_required, reason}` instead of trying.

A single client can ask for the same (RFC 9449 §5.2): one registered
with `dpop_bound_access_tokens: true` — in its dynamic registration, its
Client ID Metadata Document, or `Sake.Auth.Clients.create/2` — gets its
token requests without a proof refused, whatever the server's setting.
A server with `dpop: false` refuses such a client's token requests with
`invalid_client`, since it cannot bind them.

**Nonces.** A proof's time comes from the client's clock, so a proof
signed ahead of time stays good for its five minutes. With `nonce: true`
the server sets the time instead: the token endpoint and the MCP endpoint
answer a proof without the current nonce with `use_dpop_nonce` and a
`DPoP-Nonce` header (400 at the token endpoint, 401 at the MCP
endpoint), and send the latest nonce on every DPoP answer. A nonce is a
MAC of the time under the Sake secret (which `Sake` reads once, when it
starts, so `nonce: true` needs it by then): nothing is stored, every node
with the same secret accepts it, and it is good for five to ten minutes.
It costs a client one extra round trip now and then. A nonce does not
make a proof single use: the replay store does (see
`guides/security.md`).

Without `jose`, the metadata does not offer DPoP, the token endpoint
ignores proofs and issues bearer tokens, and the MCP endpoint refuses the
`DPoP` scheme with `invalid_request`. Asking for it by name (`dpop:
[...]`, `required:` included) without `jose` fails when Sake starts.

## What the metadata says

`/.well-known/oauth-authorization-server` lists only what is configured:
`client_credentials` in `grant_types_supported` when the subject module
defines `client_principal/1`, the JWT bearer grant when an issuer is
trusted (and `authorization_grant_profiles_supported` with the ID-JAG
profile when one of them is an identity provider), and `private_key_jwt`
in `token_endpoint_auth_methods_supported`, with
`token_endpoint_auth_signing_alg_values_supported` (RS256, PS256,
ES256, ES384), when `jose` is there. With DPoP on, both documents (the
authorization server's and the protected resource's) list
`dpop_signing_alg_values_supported`, the same four algorithms, and with
`required: true` the protected resource's says
`dpop_bound_access_tokens_required`. With `par:`, the authorization
server's lists `pushed_authorization_request_endpoint` and
`require_pushed_authorization_requests`, with `device:`
`device_authorization_endpoint` and the device code grant, with
`acr_values:` `acr_values_supported`, and with `openid:` `jwks_uri` and
the OpenID Connect scopes (the rest is in
`/.well-known/openid-configuration`, above).

`client_secret_jwt` is never listed, and the token endpoint refuses its
assertions with `invalid_client`. It is an HMAC keyed with the client
secret, and checking one needs the secret itself, while Sake keeps only
a hash of each secret it issues (see the security guide). A client that
can sign should use `private_key_jwt`; one with a secret sends it with
`client_secret_basic` or `client_secret_post`. `Sake.Client` can still
use `client_secret_jwt` with other servers and identity providers.

## CIMD trust policies

```elixir
auth: [
  ...,
  cimd: [policy: :allow_all]                     # the default: fetch any HTTPS client_id URL
  cimd: [policy: {:allow, ["claude.ai"]}]         # only these hosts
  cimd: [policy: {MyApp.CIMDPolicy, :allowed?}]   # apply(module, fun, [uri])
  cimd: false                                     # refuse every CIMD client_id
]
```

Every fetch is guarded regardless of policy: HTTPS only (unless
`allow_insecure: true`), no credentials in the URL, the host's resolved
addresses must all be public unicast (no loopback, link-local, private,
multicast, reserved or IPv4-translating ranges), no redirects are
followed, the body is capped at 64 KB, and the whole download must finish
within 5 seconds. A document may list at most 10 redirect URIs, and its
optional fields must have their JSON types. The cache holds at most 1000
documents. See `guides/security.md` for what this guard does and does not
protect against.

## DCR and rate limiting

The registration endpoint accepts any `POST /oauth/register` and hands
back a public client, with no authentication of the caller — that is the point of
dynamic registration, and also its risk: an unrate-limited registration
endpoint lets anyone mint clients. Put a rate limit in front of it (by
IP, in your router's pipeline) the same way you would any other
unauthenticated write endpoint. Even rate-limited, registrations add
up: `Sake.Auth.prune/1` forgets a dynamically registered client that,
`unused_client_ttl` seconds after registering (a day by default), holds
no live token, no consent and no pending code. Set `dcr: false` in the
auth config to turn registration off entirely (CIMD and host-registered
clients still work).

## Token lifetimes and rotation

`access_token_ttl` (default 3,600 seconds) and `refresh_token_ttl`
(default 30 days) are configurable per `Sake.Auth.Config`. Every refresh
rotates both tokens (reuse detection): presenting a refresh token a second
time revokes its whole family (every token issued from the same original
code or refresh) rather than just failing that one request — a stolen,
already-used refresh token cannot be replayed to get a fresh pair once the
legitimate client has moved on. Two concurrent refreshes of the same token
both fail closed (the store consumes it atomically); a refresh token
presented by the wrong `client_id` is burned (marked used) even though the
request is denied, so it cannot be retried against the right client
either. An authorization code is single use the same way: presenting it
again revokes every token issued for it, even when the replay races the
request that redeemed it (that request is then refused too). A client may use only the grant types it registered: a client
without `refresh_token` in its `grant_types` gets `unauthorized_client`
for a refresh (dynamic registration grants both when the client names
none).

Every refresh also asks your subject module again: `fetch/1` must still
load the person, and `authorize_resource?/2` (when you define it) must
still allow the token's resource. If either refuses, the whole family is
revoked and the client gets `invalid_grant`, so a person removed from a
tenant, or whose account is gone, loses access within one access token
lifetime. A client whose allowed `scopes:` were narrowed since the grant
renews it with only those.

## The consent page and how to replace it

The default page (`Sake.Auth.Consent.Default`) ships its own inline style
sheet and needs nothing from your app. Replace it with `consent:
MyAppWeb.MCPConsent` in the auth config; your module implements the
`Sake.Auth.Consent` behaviour: `render/1` (the `flow`, `:authorization_code`
or `:device`; client name, host, redirect
host and whether the redirect is a loopback address, both `nil` for a
device request, which has the `user_code` instead; the signed-in person's
display string, `{scope, description}` pairs, the `resource` URL, an
opaque `request` blob for a hidden field, the form's `action`, a CSRF
token — empty when your pipeline runs no CSRF protection — and your
issuer's display name) and `render_error/1` (`title`, `message`, `status`) for the
handful of error pages (unknown client, bad redirect, expired request),
and the device page's last word ("Device connected", with status 200).
The device verification page's code entry form is the optional
`render_user_code/1` (the code to prefill, the reason the last one was
refused, the person, the `request` blob, the `action` and the CSRF
token); without it, the default's is used.

Both pages are sent with `x-frame-options: DENY` and
`content-security-policy: frame-ancestors 'none'`, so no other site can
frame them.

Consent is remembered by default (`remember_consent: true`), per person,
client and resource: approving a client once for an endpoint skips the
page on a later request for the same endpoint and the same or a narrower
set of scopes, until the grant is revoked. A request for another endpoint
asks again. Set it to `false` to ask every time.

## The grants API for a settings page

```elixir
Sake.Auth.list_grants(config, subject_id)
# => [%{client_id:, client_name:, scopes:, resource:, granted_at:, family_ids: [...]}]

Sake.Auth.revoke_grant(config, subject_id, client_id)
# revokes every token family the client holds for that person, and forgets its consents
```

The revocation endpoint (`POST /oauth/revoke`) also forgets the consents
the person gave the revoking client, so its next connection asks again.

`list_grants/2` groups a person's live (unexpired, unused) refresh tokens
by client — one row per client, even if it holds tokens for more than one
resource or scope set — for an "apps connected to your account" page.

## `Sake.Auth.prune/1`

```elixir
Sake.Auth.prune(config)
```

Deletes expired codes, pushed authorization requests, device grants and tokens, remembered consents older than the
refresh token lifetime that no live token family still uses, and
dynamically registered clients that nothing has used since
`unused_client_ttl` (a day) after they registered. Schedule it — a cron job, an Oban
worker, a periodic `Task` — since neither store does this on its own; the
ETS store especially will otherwise keep every expired row in memory
forever.

## The Ecto migration

```elixir
defmodule MyApp.Repo.Migrations.AddSakeAuth do
  use Ecto.Migration
  def up, do: Sake.Auth.Migration.up()
  def down, do: Sake.Auth.Migration.down()
end
```

Both take `prefix:`. It creates `sake_oauth_clients`, `sake_oauth_codes`
(with the thumbprint of the DPoP key a code is bound to in `dpop_jkt`),
`sake_oauth_pushed_requests`, `sake_oauth_device_grants`,
`sake_oauth_tokens` (with the thumbprint of a token's DPoP key in
`jkt`) and a consents table — string primary keys throughout (hashes and
generated IDs, never the raw secrets). Point the auth config
at it with `store: {Sake.Auth.Store.Ecto, repo: MyApp.Repo}`.

The Ecto store's `put_token` never resurrects a token: it upserts on the
token's `id` with `on_conflict: {:replace_all_except, [:revoked_at,
:used_at]}`, so re-inserting a stale copy of a record (a retried write, a
race with a concurrent revoke) replaces every column *except* those two —
a token already marked revoked or used stays that way no matter what a
later write for the same `id` says about it.

A consumed authorization code is marked used rather than deleted, and kept
until it expires: its row is the fence between issuing the code's tokens
and revoking them when the code is replayed. Issuing locks the row and
inserts the pair in one transaction, unless the row shows the family
revoked; revoking the family marks the row revoked under the same lock
before it sweeps the tokens. Whichever of the two runs second sees what
the other did, so a replay that races the request redeeming the code
never leaves a live pair behind: that request gets `invalid_grant`
instead. A pushed authorization request is taken with a single `DELETE
… RETURNING`, so of two requests presenting the same `request_uri` only
one gets it. An issued device grant is the same fence for its device code,
and each poll of a device grant locks its row while it is answered and
recorded, so an approved grant is issued once.

A refresh works the same way, the refresh token it consumed being the
fence: the rotated pair is inserted in a transaction that locks that
token's row and checks it is not revoked, and revoking a family locks
the family's rows before it revokes them. A reuse that races the
legitimate refresh leaves no live pair either.

## The ETS store for development

The default, `{Sake.Auth.Store.ETS, []}`, needs no database: an `Agent`
owns a set of ETS tables, which also serializes the operations that must
be atomic (consuming a code or a refresh token, deciding on or polling a
device grant (a pushed request is taken with `:ets.take/2`, atomic on its
own), storing a code's or a device grant's tokens, revoking a
family) through the Agent's mailbox rather than a database
transaction. It is what `mix dev`
and this package's own test suite use — nothing survives a restart, which
is exactly what you want in development and exactly what you do not want
once real people have connected real clients to a deployed server.
