# Changelog

## 0.7.0 (2026-12-09)

### Changed

- **DPoP keys are P-384 where the server takes ES384.** The client made
  a P-256 key (ES256) for every authorization. It now makes a P-384 key
  (ES384) when the authorization server lists ES384 in
  `dpop_signing_alg_values_supported`, and P-256 otherwise; `:auto` also
  uses DPoP with a server that lists only ES384. Sake's own server lists
  both, so a Sake client and server now bind tokens to P-384 keys.
  `Sake.Auth.DPoP.generate_key/1` takes `:p256` (the default) or `:p384`.
- **The guides recommend RSA of 3072 bits or P-384 for `signing_keys:`**,
  after the NSA's advisory of December 2026, with the `openssl` commands
  to make them. Keys already in use keep working.

## 0.6.1 (2026-11-03)

### Fixed

- **The Ecto stores on SQLite.** `Sake.Auth.Store.Ecto` and
  `Sake.Tasks.Store.Ecto` locked rows with `SELECT ... FOR UPDATE`, which
  ecto_sqlite3 refuses ("locks are not supported by SQLite3"). On SQLite,
  every token request with a code, a device grant or a refresh token
  failed with a 500, so an OAuth client could never get a token; a task
  could not be updated, nor (with its Postgres advisory lock) started.
  On SQLite, those transactions are now `IMMEDIATE`: they hold the
  database's single write lock from their first statement, so a
  concurrent revocation or update waits for them, as it waits for the row
  lock on Postgres. Postgres and MySQL keep `FOR UPDATE`, and Postgres its
  advisory lock. The stores' shared tests now run on SQLite too.

## 0.6.0 (2026-11-03)

### Added

- **Actors: acting as someone, call by call.** `actors MyApp.MCP.Actors`
  on a server (a `Sake.Actors` module) lists who a principal may act as:
  their agents, personas, an organization's bot. The server gets the
  `list_actors` and `act_as` tools, and every other tool an optional
  `as` argument. Sake takes `as` out before the arguments are validated,
  checks it against the principal on every call, and sets `ctx.actor`
  (a `Sake.Actors.Actor`, or `nil` for the principal). So one connection
  acts as several identities, with no session, as the stateless
  `2026-07-28` revision needs. Mounted servers' tools get it too, and a
  proxied upstream never sees `as`. See `guides/actors.md`.

## 0.5.0 (2026-10-31)

### Added

- **`mix sake.release_check`**, for work on Sake itself: the `release`
  alias runs it before it publishes to Hex and tags. It checks the
  changelog's heading, the `{:sake, ...}` requirements in the docs,
  `SECURITY.md`, a clean and up-to-date `main`, and that the tag is new.

- **Paged client lists and cache metadata.**
  - **Paging:** `Sake.Client.list_tools_page/2`, `list_resources_page/2`,
    `list_resource_templates_page/2` and `list_prompts_page/2` fetch one
    page and return a `Sake.Client.Page`: its entries, its `next_cursor`
    and its cache metadata.
  - **Lazy enumeration:** `Sake.Client.reduce_list/5` goes through a
    list's entries and fetches pages only as it needs them, so it can stop
    after a bounded number of entries. It returns the session as the last
    request left it, a refreshed token included, on success and on error.
  - **Read metadata:** `Sake.Client.read_resource_result/2` returns a
    `Sake.Client.ReadResult` with the read's cache metadata.
  - **Cache metadata:** `Sake.Client.CacheInfo` holds a result's `ttlMs`
    and `cacheScope`, with `fresh?/2`.
  - **Unchanged:** the eager `list_*` functions and `read_resource/2`
    return what they did. The client still caches nothing;
    `guides/client.md` has a large-catalog example and a caching policy
    built on the metadata.

- **Resumable SSE streams** on legacy sessions (revisions 2025-03-26 to
  2025-11-25, "Resumability and Redelivery"):
  - **Server:** every event of a call's stream and of the session's `GET`
    stream has an ID, and a stream opens with `retry:` (a priming event
    on 2025-11-25). A call runs on when its connection drops, its events
    kept in a bounded buffer (`sse_buffer: [events:, age:]`); a `GET`
    with `Last-Event-ID` replays the events after it, then goes on live.
    An unknown, foreign or evicted ID gets an HTTP 400. With a pubsub the
    `GET` may land on any node. `Sake.Progress.close_stream/1` closes a
    call's connection for the 2025-11-25 polling pattern. New
    `Sake.Plug` options `resumable:` (`false` opts out), `sse_retry:` and
    `sse_buffer:`.
  - **Client:** a legacy call's stream that ends before the response is
    resumed with `GET` and `Last-Event-ID`, after the server's `retry`
    or a backoff, up to `max_reconnects:` (default 3) attempts in a row;
    then `{:error, :stream_lost, session}`.
  - The conformance scenarios `server-sse-polling` and `sse-retry` pass,
    and leave the expected failures.

- **Recoverable task execution.** A persistent task store kept a task's
  state, but its run was a process of the node that started it. When
  that node went away, the task stayed `working` until it expired, with
  nothing to finish it. Now:
  - **Leases and recovery:** every run holds a lease on its task, which
    it renews while it lives. When the lease lapses, the reaper of any
    node recovers the task under the tool's new `recovery:` option:
    `:fail` (the default, a terminal `-32603` with
    `data.reason: "worker_lost"`) or `{:retry, attempts}` (the tool runs
    again, at least once, never exactly once; answers the client already
    gave are kept). A run claims the task first, and records its outcome
    only while it holds the lease, so duplicate deliveries and stale runs
    change nothing.
  - **Runners:** `Sake.Tasks.Runner` lets a durable queue (Oban, say) run
    tasks: the runner hands `Sake.Tasks.Job.encode/1` to the queue, whose
    worker calls `Sake.Tasks.run/1`. The default,
    `Sake.Tasks.Runner.Local`, runs tasks in-process as before. Sake adds
    no dependency.
  - **External jobs:** a tool can return `{:external, handle}` to hand its
    task to an outside system, which reports back with
    `Sake.Tasks.complete/3`, `fail/3` and `progress/5`.
  - **Options:** new `tasks:` options `runner:` and `lease:`.
    `Sake.Tasks.Store` has an optional `orphans/2`.

  For an app on `Sake.Tasks.Store.Ecto` with an existing table: add the
  new columns with `Sake.Tasks.Migration.add_execution/1`. Existing task
  tools run as before, in-process, with no queue or database added. See
  "State and execution" in `guides/tasks.md`.

- **`Sake.Extension`: implement an MCP extension (SEP-2133) on a Sake
  server.** Before, `extensions:` could only advertise an extension. Sake
  answered its methods as unknown, so an extension needed a fork or a
  Plug of its own. `use Sake.Extension, id: "com.example/widgets"`
  declares methods and notifications, `settings/1` and `handle/3`, and
  `extensions [...]` in `Sake.Server` serves them. They go through the
  same endpoints (HTTP, stdio, `Sake.Test`), `:before_request`
  middleware, scopes and authentication, errors, telemetry and tracing
  as core methods.
  - Negotiation: `client: :required` and `since:`, plus extension-defined
    result types (`result_types:`) sent only to a client that declared
    the extension. `Sake.Extension.notify/4` sends notifications to
    `subscriptions/listen` streams that ask for the extension's
    identifier, and to legacy sessions.
  - Compile errors: a method of the protocol, two extensions with one
    method or one identifier, an identifier also in `extensions:`.
  - Composition: a mounted server's extensions are the parent's. A
    proxy advertises and serves only the extensions it implements, never
    an upstream's.
  - Skills are now served through this machinery. See
    `guides/extensions.md`.

- **JSON Schema 2020-12 validation.** `Sake.Schema.Validator` validates a
  tool's arguments against its whole input schema. That covers local
  `$ref`s (pointers, `$anchor`s, embedded `$id`s), `allOf`, `anyOf`,
  `oneOf`, `not`, `if`/`then`/`else`, `dependentSchemas`,
  `dependentRequired`, `unevaluatedProperties`/`unevaluatedItems`,
  `prefixItems`, `contains`, `const`, type lists and `null`,
  `multipleOf`, the exclusive bounds and the size keywords. Before, a raw
  `input_schema:` was validated only for what `arg` lines emit, and the
  rest was accepted without being checked, so a published schema could
  promise validation the tool did not get. No remote reference is
  fetched, and work is bounded (64 nested references, 100 000 schemas
  per validation). A raw `input_schema:` or `output_schema:` is checked
  when the tool compiles. Another `$schema` dialect, `$dynamicRef` or
  `$recursiveRef`, a `$ref` that does not resolve within the schema, or a
  `pattern` that does not compile is a compile error. See "Raw schemas"
  in `guides/tools.md`.
- **`Sake.Tool.Result`**, for a structured result of any JSON type:
  `{:ok, Sake.Tool.Result.new(structured: [], text: "No issues")}`.
  `structured:` may be `[]`, `nil`, a string, a number or a boolean,
  which the convenient return forms read as no content or as text. The
  model's text or content, `_meta` and `isError` are given on their own.
- **Output validation.** A local tool's structured result is checked
  against its output schema. A mismatch is logged by default; with
  `validate_output: :error` the client gets a tool error instead.
  `output_schema:` takes a raw schema.

- **Skills over MCP** (the `io.modelcontextprotocol/skills` extension,
  SEP-2640, as its beta specification has it against base revision
  2026-07-28). A library or app can ship the workflows that use its
  tools as skills: a `SKILL.md` and its files, which a client finds when
  it connects and loads when its model needs them. Before, a server
  could only put that text in an ordinary resource or its instructions,
  which no client discovers as a skill. See `guides/skills.md`.
  - `use Sake.Skill, dir: "..."` compiles a skill directory into a
    module, checking it (frontmatter, name, the 512-file and 16 MiB
    limits) and computing its manifest, each file's size and SHA-256
    digest. `skills [...]` in `Sake.Server` lists it.
  - `Sake.Skill.Catalog` serves skills the host gives at runtime, from
    `Sake.Skill.build/2` (a complete manifest) or `Sake.Skill.dynamic/2`
    (`"resources": "dynamic"`), listed in full, in part or not at all,
    and found by URI either way.
  - A server with skills declares the extension with
    `directoryRead: true`, on every revision. It answers `skills/list`,
    `skills/get` and `resources/directory/read`, serves the files with
    `resources/read`, and lists each `SKILL.md` in `resources/list` for
    clients without the extension. A server without skills declares and
    answers nothing new.
  - A mounted server's skills take its prefix (`skill://billing/refunds/SKILL.md`),
    their digests unchanged; `scope:`, `authentication:`, `only:`,
    `except:` and `:after_list` plugs (`kind: :skills`) apply to them as
    to other components.
  - `Sake.Proxy` passes its upstream's skills on with `skills: true`
    (off by default).
  - `Sake.Client.skills?/1`, `list_skills/1`, `get_skill/2`,
    `read_skill_file/4` (which checks each file against the skill's
    manifest and frontmatter with `Sake.Skill.verify/3`) and
    `read_resource_directory/2`, and their `Sake.Test` counterparts.
  - The conformance suite's skills scenarios run as supported, server
    and client, where they passed as not applicable before.

  For an app, nothing changes until it lists a skill. An `:after_list`
  plug of a server with skills is now also called with `kind: :skills`;
  one that matches only some kinds needs a clause that passes the rest
  on. `Sake.Resource.Spec` has a new `skill` field.

### Security

- **Safe floors for dependencies with advisories.** The requirements
  now exclude the versions that the EEF advisories name:
  - `jose` (optional) is `~> 1.11 and >= 1.11.13`: the AES-GCM tag
    forgery, the RSAES-PKCS1-v1_5 padding oracle, ECDSA signature
    malleability and five more (EEF-CVE-2026-65625 to 65632).
  - `phoenix_html` (optional) is `~> 4.4`: attribute injection in
    `attributes_escape/1` (EEF-CVE-2026-117645).
  - `plug_crypto` is now a direct requirement, `~> 2.2 and >= 2.2.1`,
    because Sake calls `Plug.Crypto` itself: the secret key base in
    stack trace arguments (EEF-CVE-2026-105963).
  - `bandit` (dev and test only) is `>= 1.14.1`: twelve HTTP/1.1,
    HTTP/2 and WebSocket advisories.

  `cowlib` 2.21.0 (EEF-CVE-2026-43966) stays in the lock: it has no
  fixed release yet, and it comes only from `bypass` in the tests.

### Fixed

- `Sake.Client` took any answer to its `server/discover` probe for a
  modern server's, even one without `supportedVersions`: a legacy server
  that answers every method with an empty result was spoken to as a
  modern one. Such a result now means legacy, and the client initializes.

- **A proxied tool's schema and structured result keep what the
  upstream sent.** An upstream input schema without a top-level `type`
  was replaced by an open object, which lost its composition, references
  and every constraint. It is now kept, with `"type": "object"` added.
  An upstream's `structuredContent` that was not an object (`[]`,
  `null`, a scalar) was dropped; it now passes through on 2026-07-28.

- **`structuredContent` is an object on the revisions before
  2026-07-28.** A list result was sent as an array in
  `structuredContent` on every revision, though 2025-06-18 and
  2025-11-25 allow only an object there. On those revisions it is now
  left out, and its JSON text stays. An output schema whose root is not
  an object is listed on 2026-07-28 only, which allows one.

- **An MCP App's own calls under a mount prefix.** A mount renamed an
  app's tools and its `ui://` URI, but the names written into the app's
  HTML and JavaScript stayed the mounted server's own. So an app served
  through a prefixed mount called tools the host does not list (the dev
  server's issue board called `issue_details`, not `up_issue_details`),
  or a tool of the host that happened to have that name.
  `Sake.UI.names/2`, `tool_name/2` and `resource_uri/2` give an app the
  names the client knows, under every prefix between its server and the
  one the client reached. `Sake.UI.json_script/2` renders them into the
  document for its script. `Sake.Context` has a new `prefixes` field, set
  for a mounted component. An app that names its tools this way works
  served directly, mounted, nested, or mounted twice. An app behind a
  prefixed `Sake.Proxy` still uses its upstream's names; this is now
  documented. See "Names under a mount" in `guides/apps.md`.

- **A task of a tool the `:after_list` plugs hide is not found.** An
  `:after_list` plug that drops a tool hides it for calls too, but
  `tasks/get`, `tasks/update` and `tasks/cancel` checked only the task's
  owner and scopes. A principal the plugs stopped letting in (a revoked
  user, say) could still read the result of a task it started before,
  answer it or cancel it. These requests now ask the plugs about the
  task's tool, as a call does, and a task of a tool they drop, or that the
  server no longer has, is answered as a task that does not exist. So is
  a task a `subscriptions/listen` request names.

- **`ctx.client_info` on a legacy session over HTTP.** On the
  handshake-era revisions (2025-03-26, 2025-06-18, 2025-11-25) through
  `Sake.Plug`, a component's `ctx.client_info` was always `%{}`: the
  session did not keep the `clientInfo` of its `initialize`, so an app
  could not tell which client called (Claude Code, for one, still
  connects this way), and the `client_name` of the
  `[:sake, :server, :request]` telemetry and of middleware was `nil`.
  The session ID now carries the client's `name`, `title` and `version`
  (only these, as the ID rides in a header on every request), and
  `ctx.client_info` has them, as over stdio. `Sake.Test`'s in-memory
  client on `era: :legacy` does the same. A session ID minted before
  this keeps working, with `ctx.client_info` `%{}` until the client
  initializes again. `Sake.Server.Session.mint/4` takes the client's
  `clientInfo` in place of the log level and nonce, which only
  `renew/3` sets.

## 0.4.4 (2026-10-21)

### Added

- `absent: :omit` (`use Sake.Tool`): a tool gets its arguments as the
  client sent them. By default, an optional argument the client left out
  is `nil` in the arguments (or its `default`), at every level. With
  `absent: :omit`, a left-out argument with no default is left out of
  the map, in nested objects and the objects of arrays too. Thus the
  tool can tell a left-out argument from one sent as `null`. The default
  behaviour does not change. "Arguments" in the tools guide. (#88)

## 0.4.3 (2026-10-21)

Documentation only. Nothing changes in the code.

### Documentation

- `SECURITY.md` says what is in scope: a request, token or upstream
  response that gets past Sake's authorization, gets or forges a
  credential, sends a token where it should not go, or crashes the
  server.
- The README links to `CONTRIBUTING.md`: when a change needs an issue
  first, and what a pull request needs.

## 0.4.2 (2026-10-20)

For libraries that mount into a host's Sake server, and their hosts.

### Fixed

- **Phoenix 1.7 hosts.** The optional Phoenix was `~> 1.8`, so a host
  on Phoenix 1.7, or a library depending on Sake tested on one, could
  not resolve its dependencies, even without using `Sake.Router`. Nothing
  in Sake needs 1.8: `Sake.Router`'s macros are `forward`, `get`, `post`
  and `match`, and the test host's endpoint and router are as `mix
  phx.new` generates them on 1.7 too. The requirement is now `~> 1.7.14
  or ~> 1.8`, and CI runs the tests on Phoenix 1.7.14 (`phoenix-1.7`).

### Added

- `ctx.base_url` (`Sake.Context`): the URL of the endpoint the request
  reached, as its clients reach it (`https://example.com/acme/mcp`), for
  a tool that builds absolute URLs to its host. `Sake.Plug` sets it from
  the request; with `auth:`, its origin is the one the token's audience
  is on. `nil` over stdio and in `Sake.Test`'s in-memory client, which
  takes `base_url:`.
- `Sake.Test.mcp_connect/2`: `connect/2` under another name, for a test
  that imports `Phoenix.ChannelTest`, whose `connect` macro clashes with
  it. "Beside `Phoenix.ChannelTest`" in the testing guide.

## 0.4.1 (2026-10-17)

Two fixes: for apps behind a proxy, and for an `{m, f, a}` secret.
Nothing changes for an app that receives requests with the host its
clients asked for and gives its secret as a binary.

### Fixed

- `Sake.Auth` named the resource from the request's host, but accepts
  only resources on its issuer's origin. Behind a proxy that sends its
  upstream's host (`myapp.fly.dev`, `app.internal`), the protected
  resource metadata named a resource the authorize endpoint then refused
  with `invalid_target`, and no MCP client could sign in. The metadata,
  the `WWW-Authenticate` challenges, the audience a token must carry and
  the URL a DPoP proof must name are now all on the issuer's origin,
  whatever host the request arrives with.
- An issuer with a path (`https://example.com/auth`) put the path into
  the resource it accepted (`https://example.com/auth/mcp` for
  `/mcp`). The resource is now on the issuer's origin alone.
- **An `{m, f, a}` secret is called when it is used, not when `Sake`
  starts.** `{Sake, secret_key_base: {MyAppWeb.Endpoint, :config,
  [:secret_key_base]}}`, as the docs show it, sits before the endpoint
  in the supervision tree, and the endpoint's `config/1` raises until
  the endpoint has started: `Sake` failed to start and the host app
  never booted. `Sake` now keeps the `{m, f, a}` as given and calls it
  the first time the secret is needed. A secret that is neither a
  binary of at least 32 bytes nor an `{m, f, a}` is still refused when
  `Sake` starts.

### Added

- `url:` for an external authorization server (`Sake.Auth.External`):
  the origin clients reach the app's endpoints at, for the resource the
  metadata names, the default audience and DPoP proofs. Without it, the
  request's own origin, as before.
- A warning, once per node, when the protected resource metadata is
  asked for at another origin than the one it names: a sign that the app
  is behind a proxy it does not rewrite for.
- "Behind a proxy" in the security guide: what Sake takes from the
  request, and `Plug.RewriteOn` for the rest of the app.

## 0.4.0 (2026-10-17)

The auth roadmap (#73). `Sake.Auth` gains the device authorization
grant, pushed authorization requests, step-up on how the person signed
in (RFC 9470) and OpenID Connect, and `Sake.Client` speaks each of
them. Each is off until the host turns it on (`device:`, `par:`,
`openid:`, or an `authentication:` requirement). For a host that turns
none on, one thing changes on the wire: the authorize endpoint acts on
the `dpop_jkt`, `acr_values` and `max_age` parameters, which it ignored
before (see "Breaking"). Underneath, authorization
now depends on nothing else in Sake, and every OAuth endpoint is a
core of pure functions behind a thin plug, the shape each new endpoint
followed.

Before 1.0, breaking changes come without shims: they are all listed
below, most of them for a store, a consent module or a subject module
of your own.

### Upgrading from 0.3

`Sake.Auth.Migration` creates the 0.4 tables from scratch. A database
that `Sake.Auth.Store.Ecto` already used with 0.3 needs this migration
of your own (add `prefix:` to each `table/2` and `index/3` if you gave
`Sake.Auth.Migration` one):

    defmodule MyApp.Repo.Migrations.UpgradeSakeAuthTo04 do
      use Ecto.Migration

      def change do
        alter table(:sake_oauth_clients) do
          add(:require_pushed_authorization_requests, :boolean, null: false, default: false)
        end

        alter table(:sake_oauth_codes) do
          add(:dpop_jkt, :string)
          add(:acr, :string)
          add(:auth_time, :utc_datetime)
          add(:nonce, :text)
        end

        alter table(:sake_oauth_tokens) do
          add(:acr, :string)
          add(:auth_time, :utc_datetime)
        end

        create table(:sake_oauth_pushed_requests, primary_key: false) do
          add(:hash, :string, primary_key: true)
          add(:client_id, :string, null: false)
          add(:redirect_uri, :text, null: false)
          add(:state, :text)
          add(:code_challenge, :string, null: false)
          add(:scopes, {:array, :string}, null: false, default: [])
          add(:resource, :text, null: false)
          add(:extra, :map, null: false, default: %{})
          add(:expires_at, :utc_datetime, null: false)
          add(:inserted_at, :utc_datetime, null: false)
        end

        create(index(:sake_oauth_pushed_requests, [:expires_at]))

        create table(:sake_oauth_device_grants, primary_key: false) do
          add(:hash, :string, primary_key: true)
          add(:user_code_hash, :string, null: false)
          add(:client_id, :string, null: false)
          add(:scopes, {:array, :string}, null: false, default: [])
          add(:resource, :text, null: false)
          add(:status, :string, null: false)
          add(:subject_id, :string)
          add(:extra, :map, null: false, default: %{})
          add(:acr, :string)
          add(:auth_time, :utc_datetime)
          add(:interval, :integer, null: false)
          add(:expires_at, :utc_datetime, null: false)
          add(:last_polled_at, :utc_datetime_usec)
          add(:revoked_at, :utc_datetime)
          add(:inserted_at, :utc_datetime, null: false)
        end

        create(unique_index(:sake_oauth_device_grants, [:user_code_hash]))
        create(index(:sake_oauth_device_grants, [:expires_at]))
      end
    end

It leaves the same columns, types, defaults and indexes as a fresh
`Sake.Auth.Migration.up/1`. The ETS stores need nothing.

### Breaking

Authorization now depends on nothing else in Sake (#66): the rest of
Sake calls `Sake.Auth` and `Sake.Client.Auth`, never the other way
round, and a test fails on any call out of them. Nothing changes on the
wire: the 401 and 403 responses are the same bytes.

- `Sake.Client.Challenge` is now `Sake.Auth.Challenge`, a parsed
  `WWW-Authenticate` challenge on the client and the challenge an
  endpoint refuses a token with on the server (`status`,
  `www_authenticate`). Match `%Sake.Auth.Challenge{}` in place of
  `%Sake.Client.Challenge{}`; the old name is gone.
- `Sake.Auth.extension/1` is now `Sake.Protocol.auth_extension/1`.
- `Sake.Auth.Token`, `Sake.Auth.DCR`, `Sake.Auth.Revoke` and
  `Sake.Auth.CIMD` are internal (`@moduledoc false`): mount the token,
  registration and revocation endpoints with `Sake.Router` or
  `Sake.Auth.RouterPlug`. The public modules are listed in the
  `Sake.Auth` documentation.
- `Sake` reads the signing secret (`secret_key_base:`, else
  `config :sake, :secret_key_base`) once, when it starts with `auth:`
  or `external_auth:`, and keeps it in the configuration (the new
  `secret` field of `Sake.Auth.Config` and `Sake.Auth.External`).
  Before, the authorize page and the DPoP nonces read it at every
  request, so a secret set in the application environment after `Sake`
  started was picked up; now it must be there when `Sake` starts.
- `Sake` starts authorization as one child, `Sake.Auth.Supervisor`, in
  place of the store, the CIMD cache, the replay table and the
  introspection cache side by side, and keeps its configuration under
  the `persistent_term` keys `{Sake.Auth, :config}` and
  `{Sake.Auth.External, :configs}` (were `{Sake, :auth}` and
  `{Sake, :external_auth}`). Code that read or wrote those keys, or
  looked for the processes under `Sake.Supervisor`, needs the new ones.

Each OAuth endpoint is now a core and an adapter (#67): the OAuth rules
are pure functions over the configuration and plain data, and the plugs
only parse the request, call them and render the answer (see "Cores
and adapters" in the `Sake.Auth` documentation). The plugs keep their
names and routes, and nothing changes on the wire: every response is
the same bytes. Two undocumented functions moved with the rules:

- `Sake.Auth.Authorize.resource/2` is now
  `Sake.Auth.AuthorizationRequest.resource/2`, and
  `Sake.Auth.Token.grant_types/1` is now
  `Sake.Auth.TokenGrants.grant_types/1`. Both are internal; code that
  called them anyway needs the new names.

The device authorization grant (#68) adds to the consent page and the
store:

- `Sake.Auth.Consent`'s `render/1` gets a `flow` assign,
  `:authorization_code` or `:device`, and a `user_code` (nil in the code
  flow). For `:device` (the device verification page), `redirect_host`
  and `loopback?` are `nil`: a custom consent module that shows them
  must handle that, or it fails on that page. The new
  `render_user_code/1` is optional; `Sake.Auth.Consent.Default`'s is
  used without it. Nothing changes for a host without `device:`.
- `Sake.Auth.Store` has five more callbacks, `put_device_grant/2`,
  `get_device_grant_by_user_code/2`, `decide_device_grant/3`,
  `poll_device_grant/4` and `put_device_tokens/3`, and `revoke_family/2`
  revokes the device grant a family was born of too: a store of your
  own needs them. `Sake.Auth.Migration.up/1` creates
  `sake_oauth_device_grants`: an existing database needs that table
  (copy it from `Sake.Auth.Migration` into a migration of your own, or
  run `down/1` and `up/1` again where losing the data does not matter).

Pushed authorization requests (#69) add to the store, the records and
the token endpoint:

- `Sake.Auth.Store` has two more callbacks, `put_pushed_request/2` and
  `consume_pushed_request/2` (atomic: of two concurrent calls only one
  gets the request), for the new `Sake.Auth.PushedRequest`, and
  `prune/3` deletes the expired ones (a live one keeps its dynamically
  registered client). A store of your own needs them.
- `Sake.Auth.Code` has a `dpop_jkt` field, and `Sake.Auth.Client` a
  `require_pushed_authorization_requests` field, which a store must
  keep. `Sake.Auth.Migration.up/1` creates `sake_oauth_pushed_requests`
  and adds `sake_oauth_codes.dpop_jkt` and
  `sake_oauth_clients.require_pushed_authorization_requests`: an
  existing database needs them (in a migration of your own, or `down/1`
  and `up/1` again where losing the data does not matter).
- With DPoP on (the default when `jose` is there), the authorize endpoint
  takes the `dpop_jkt` parameter (RFC 9449 §10), with or without `par:`:
  a request with one gets a code bound to that key, which the token
  endpoint redeems only with a proof made with it (`invalid_grant`
  otherwise), and a request whose `dpop_jkt` is not a SHA-256 thumbprint
  is sent back with `invalid_request`. Before, the parameter was
  ignored.
- `Sake.Client.Auth` pushes its authorization requests to every server
  whose metadata lists a `pushed_authorization_request_endpoint` (`par:
  :auto`, the default): the `authorize:` function then gets a URL with
  only `client_id` and `request_uri`. `par: false` keeps them in the
  URL, unless the server requires pushed requests.

Step-up on how the person signed in (#70, RFC 9470) adds to the
records, the store and the client's errors. Nothing changes on the wire
for a server that declares no `authentication:` and a client that sends
no `acr_values` or `max_age`:

- `Sake.Auth.Code`, `Sake.Auth.TokenRecord` and `Sake.Auth.DeviceGrant`
  have `acr` and `auth_time` fields, and `Sake.Auth.DeviceGrant` an
  `extra` map (the device request's `acr_values` and `max_age`, as
  `Sake.Auth.PushedRequest`'s), which a store must keep.
  `c:Sake.Auth.Store.decide_device_grant/3`'s approval is now
  `{:approved, subject_id, scopes, %{acr: acr, auth_time: datetime}}`
  (was `{:approved, subject_id, scopes}`), and sets both on the grant: a
  store of your own needs the new shape. `Sake.Auth.Migration.up/1` adds
  `acr` and `auth_time` to `sake_oauth_codes`, `sake_oauth_tokens` and
  `sake_oauth_device_grants`, and `extra` to the last: an existing
  database needs them (in a migration of your own, or `down/1` and
  `up/1` again where losing the data does not matter).
- The authorize endpoint, a pushed request and the device authorization
  endpoint take `acr_values` and `max_age` (before, ignored as unknown
  parameters): a `max_age` that is not a non-negative integer is
  refused with `invalid_request`, and a person whose sign-in does not
  meet them is sent to `c:Sake.Auth.Subject.reauthenticate/2`, or, by
  default, shown the error page "Sign in again to continue". Without
  `c:Sake.Auth.Subject.authentication/1` no sign-in meets them. A
  subject module that already defines `authentication/1` or
  `reauthenticate/2` for something else must rename them.
- `Sake.Client` without `auth:` returns a 401 whose challenge is
  `insufficient_user_authentication` as
  `{:error, {:insufficient_user_authentication, challenge}}` (was
  `{:error, {:unauthorized, challenge}}`), and with `auth:` steps up on
  it (below) instead of trying the refresh token and the whole flow. A
  machine grant ends with `{:error, {:auth,
  {:insufficient_user_authentication, challenge}}}`.

OpenID Connect (#72) adds to the records, the store, the routes and the
subject module. Nothing changes on the wire without `openid:`:

- `Sake.Auth.Code` has a `nonce` field (the authorization request's
  OpenID Connect `nonce`), which a store must keep.
  `Sake.Auth.Migration.up/1` adds `sake_oauth_codes.nonce`: an existing
  database needs it (in a migration of your own, or `down/1` and `up/1`
  again where losing the data does not matter).
- `Sake.Auth.Subject` has a new optional callback, `claims/2`: a subject
  module that already defines `claims/2` for something else must
  rename it.
- `sake_oauth_api()` and `Sake.Auth.RouterPlug` route `GET /jwks` and
  `GET` and `POST /userinfo` under the OAuth scope (a 404 without
  `openid:`), and `Sake.Auth.WellKnown` answers
  `/.well-known/openid-configuration` (a 404 without it): a host with
  routes of its own at those paths must move them.
- `Sake.Client.Auth` sends a `nonce` with every authorization request
  whose scopes include `openid` (a server may list it in its
  `scopes_supported`), with or without `openid: true`.

### Authorization

- The device authorization grant (RFC 8628), for a CLI, a headless agent
  or a device with no browser, with `device: true` (or `[expires_in:,
  interval:]`) in the auth config: `POST /oauth/device_authorization`
  starts it, the person enters the user code on the new verification
  page (`Sake.Auth.DeviceVerification`, at `/oauth/device`, mounted by
  `sake_oauth_authorize()` inside the signed-in pipeline) and approves on
  the consent page, and the token endpoint's
  `urn:ietf:params:oauth:grant-type:device_code` grant answers the
  client's polls (`authorization_pending`, `slow_down`, `access_denied`,
  `expired_token`) and issues the tokens once, DPoP-bound when the poll
  carries a proof. The decision goes through the subject module's
  `authorize_resource?/2` and `scopes_for/2` as in the code flow, and is
  remembered as a consent, but a remembered consent never skips the
  page. User codes are 8 characters without look-alikes, stored with an
  HMAC, and each signed-in person may enter five a minute. The metadata
  lists `device_authorization_endpoint` and the grant type, and dynamic
  registration takes the grant (with no redirect URI) only with
  `device:`. See "Devices and CLIs without a browser" in
  `guides/authorization.md`.
- Pushed authorization requests (RFC 9126), with `par: true` (or
  `[required: true, expires_in: 60]`) in the auth config: `POST
  /oauth/par` (mounted by `sake_oauth_api()` and `Sake.Auth.RouterPlug`)
  takes an authorization request from a client authenticated as at the
  token endpoint, public clients included, validates it as the authorize
  endpoint does, and answers with a `request_uri` good once, for 60
  seconds by default, for that client alone (stored hashed). The
  authorize endpoint takes `client_id` and `request_uri`, ignores every
  other query parameter, and goes on as for a request sent directly; an
  unknown, expired, used or another client's `request_uri` gets an error
  page. A push with a DPoP proof, or a `dpop_jkt`, binds the code to the
  key. `required: true`, or a client registered (dynamically, in its
  Client ID Metadata Document, or with `Sake.Auth.Clients.create/2`)
  with `require_pushed_authorization_requests`, refuses requests that
  were not pushed with `invalid_request`. The metadata lists
  `pushed_authorization_request_endpoint` and
  `require_pushed_authorization_requests`. Without `par:` nothing
  changes. See "Pushed authorization requests (PAR)" in
  `guides/authorization.md`.
- Step-up authentication (RFC 9470). Two optional callbacks on the
  subject module:
  `authentication/1` says how and when the signed-in person signed in
  (`%{acr: acr, auth_time: datetime}`, by default both `nil`; Sake runs
  no MFA itself), and `reauthenticate/2` sends them to sign in again, or
  to do MFA, and back to the current URL (by default an error page).
  The authorize endpoint, a pushed request (the `request_uri` is kept for
  the return) and the device verification page (back to the page with
  the code filled in) check a request's `acr_values` (any one of them)
  and `max_age` (seconds; `0` is a sign-in within the last minute)
  against it before anything is decided. The code and the device grant
  carry the approval's `acr` and `auth_time` into the tokens, and a
  refresh keeps them: a refresh is no new sign-in. `acr_values: [...]`
  in the auth config lists the classes the host's login offers: the
  metadata says `acr_values_supported`, a request's values are narrowed
  to them, and one that names none is `invalid_request`.
  `Sake.Auth.External` reads the `acr` and `auth_time` claims of JWT,
  introspection and callback tokens into `Sake.Auth.TokenRecord`. See
  "Step-up authentication: MFA for a dangerous tool" in
  `guides/authorization.md`, and "Step-up authentication: the claims to
  issue" in `guides/external_auth.md`.
- OpenID Connect, with `openid: true` (or `[id_token_ttl: seconds]`) and
  `signing_keys: [[kid: "...", pem: pem]]` in the auth config (it needs
  `jose`; Sake raises at start without it, or without a key). The keys
  are PEM private keys, RSA (RS256), P-256 (ES256) or P-384 (ES384),
  each with a `kid` of its own: the first signs, all of them are
  published at `GET /oauth/jwks` (the metadata's `jwks_uri`), so a key
  is rotated by putting the new one first. `openid`, `profile` and
  `email` are the authorization server's own scopes, granted on the
  consent page (and narrowed by `scopes_for/2`) like any other. A grant
  for `openid` (the code flow, a pushed request, the device flow, and
  every refresh) gets an `id_token` with `iss`, `sub` (the subject
  module's `id/1`), `aud` and `azp` (the client), `iat`, `exp`, `acr`
  and `auth_time` when known (a refresh keeps the original ones),
  `at_hash`, and, on the code flow, the request's `nonce` (at most 512
  bytes; `invalid_request` otherwise). The optional
  `c:Sake.Auth.Subject.claims/2` returns the person's `profile` and
  `email` claims (none by default; Sake never reads your user schema),
  which `GET` or `POST /oauth/userinfo` returns with `sub`, for a Bearer
  or DPoP token holding `openid` whatever resource it is bound to;
  without `openid` it is a 403 `insufficient_scope`, and every refusal
  is an OAuth error (RFC 6750), not JSON-RPC. A request for `openid`
  may name the userinfo endpoint as its `resource`, and gets it when it
  names none and none can be chosen. `/.well-known/openid-configuration`
  serves the authorization server metadata with `userinfo_endpoint`,
  `subject_types_supported`, `id_token_signing_alg_values_supported`
  and `claims_supported`. See "OpenID Connect: who signed in" in
  `guides/authorization.md`.

### Client

- `grant: :device` in `Sake.Client.Auth` runs the device grant against
  any authorization server whose metadata lists a
  `device_authorization_endpoint`: `:device_prompt` shows the person the
  code (by default `Sake.Client.Auth.Device.prompt/1` logs it), and the
  client polls at the server's `interval`, five seconds more after each
  `slow_down`, until the person decides; `{:error, {:auth,
  :access_denied}}`, `{:error, {:auth, :expired_token}}`, or `{:error,
  {:auth, :no_device_endpoint}}` without the endpoint. Refresh, step-up
  and a 401 work as in the code flow, a new code shown where the browser
  would have opened. See "A person without a browser here" in
  `guides/client.md`.
- `Sake.Client.Auth` pushes the authorization request (RFC 9126) to a
  server whose metadata lists a `pushed_authorization_request_endpoint`,
  authenticated as a token request and with a DPoP proof when it uses
  DPoP, and opens the authorization endpoint with only `client_id` and
  `request_uri`. `par: false` turns it off, except for a server that
  requires pushed requests; a refused push is `{:error, {:auth,
  {:par_failed, status, body}}}`. See "Pushed authorization requests" in
  `guides/client.md`.
- `Sake.Client.Auth`'s `static: true`, which `Sake.Test` uses, is a
  documented option: the token the `:store` holds is sent as it is, and
  a 401 or a 403 comes back to the caller instead of running the flow.
- `Sake.Client.Auth` steps up on a 401 `insufficient_user_authentication`
  (RFC 9470): the code flow (pushed or not) or the device flow runs again
  with the challenge's `acr_values` and `max_age`, the scopes asked for
  so far and any the challenge names, once for one request (a DPoP nonce
  retry does not count); a sign-in still refused comes back as
  `{:error, {:insufficient_user_authentication, challenge}, session}`.
  `Sake.Auth.Challenge` has `acr_values` and `max_age`. See "Step-up on
  how the person signed in" in `guides/client.md`.
- `openid: true` in `Sake.Client.Auth` adds the `openid` scope to the
  code and device flows with a server that lists it, sends a `nonce`,
  and checks the `id_token` it gets back (the signature with a key from
  the server's `jwks_uri`, `iss`, `aud`, `exp`, the `nonce`, `at_hash`;
  a refresh's must name the same `sub`), or ends with `{:error, {:auth,
  {:invalid_id_token, reason}}}`. `Sake.Client.Auth.id_token_claims/1`
  returns the verified claims of a session. It needs `jose`. See "Who
  signed in: OpenID Connect" in `guides/client.md`.

### Server

- A tool's `{:ok, map_or_list, text: text}` sends `text` (a string or a
  list of `%Sake.Content{}`) as the result's `content` in place of the
  JSON, with `structuredContent` unchanged: the model reads a summary
  while an MCP App renders the full data. Without `text:` nothing
  changes. See "Output and results" in `guides/tools.md`.
- `authentication: [acr: ["mfa"], max_age: 300]` on a tool, a resource
  or a prompt (and on `use Sake.Server`, for all its components, mounted
  ones included) asks how the token's person signed in (RFC 9470): with
  one of those authentication context classes, at most that many seconds
  ago. A token that does not meet it gets a 401 with `Bearer` (or
  `DPoP`) `error="insufficient_user_authentication"`, `acr_values` and
  `max_age`, built as a `Sake.Auth.Challenge` and sent by `Sake.Plug` as
  `insufficient_scope` is; one that lacks the component's scopes as well
  gets that challenge with their `scope`, so one new grant covers both.
  The components stay listed, and an endpoint without authorization is
  not gated. `Sake.Middleware.require_authentication/2` asks for a
  requirement that depends on the arguments, and the halt reason
  `{:insufficient_user_authentication, requirement}` is the same
  refusal. `Sake.Test.connect/2` and `Sake.Test.access_token/1` take
  `acr:` and `auth_time:`. See "Step-up authentication" in
  `guides/tools.md`.

### Security

- A modern `subscriptions/listen` stream honours a resource in
  `resourceSubscriptions` on the terms of a legacy `resources/subscribe`:
  the resource declares `subscribe: true`, `:after_list` middleware does
  not hide it, and the token carries its scopes. Before, a token without
  the resource's scopes could follow its updates, and a URI that named
  nothing was acknowledged. Any other URI is now left out of the
  acknowledgement, and the stream gets no updates for it (#33).
- `Sake.Auth.External` refuses a token whose `cnf` binds it any other
  way than DPoP's `jkt`, such as a client certificate (`cnf.x5t#S256`,
  RFC 8705): a 401 like any invalid token, and the refusal reason
  `:unsupported_confirmation`. Sake cannot check such a binding, and
  took the token as an unbound bearer token before. This holds for JWT,
  introspection and callback tokens alike (#71).

## 0.3.0 (2026-10-17)

For hosts that give different people different access, and for
libraries that ship a server their hosts serve or mount. Nothing
changes for a host that uses none of it.

### Authorization

- `c:Sake.Auth.Subject.scopes_for/2` (optional): the scopes a person may
  hold for an endpoint URL, as a list or `:all`. Without it a person
  `authorize_resource?/2` lets through was granted every scope the client
  asked for. With it, the authorize page grants, and the consent page
  shows, only the requested scopes the person may hold, and refuses a
  request left with none (`access_denied`); a machine client's or JWT
  grant's token gets only those of its principal; a refresh renews only
  those the person may still hold, and revokes the grant when none is
  left; and every request narrows the token's scopes to those of the
  principal `fetch/1` loads, so a person whose role changes loses a scope
  at once. The tokens of an external authorization server are not
  narrowed. See "Who may hold which scopes" in `guides/authorization.md`.

### Server

- `mount` takes `only:` or `except:`: a list of the mounted server's
  components, each a module, a tool or prompt name, or a resource URI,
  to mount some of them. An entry that names nothing, a kept tool whose
  MCP App is left out, both options together, and a filter on a server
  that lists a proxy's upstream are compile errors. See "Mounting some of
  a server" in `guides/composing.md`.

### Documentation

- `guides/libraries.md`: shipping a server in a library, with Sake as an
  optional dependency, configuration read at runtime, an opaque
  principal, namespaced scopes, how the host serves or mounts it, and
  names as the library's API.

## 0.2.0 (2026-10-17)

The first release meant for use: a server for both protocol eras, an
OAuth 2.1 authorization server on the host's own login (or the host's
own authorization server instead), and a client that runs the MCP
authorization flow itself.

### Server

- `Sake.Server`, `Sake.Tool`, `Sake.Resource`, `Sake.Prompt`: declare
  tools, resources (fixed and templated, with subscriptions and
  completion) and prompts with a small DSL, compiled to JSON Schema.
- `Sake.Plug`: one endpoint serving the modern (2026-07-28), stateless
  protocol and the three handshake-era revisions (2025-11-25, 2025-06-18,
  2025-03-26) side by side, with Server-Sent Events streaming, progress
  and log notifications, and Origin checking. With `pubsub:` on the
  `Sake` child, notifications, and a legacy session's subscriptions and
  answers to the server's requests, reach whichever node holds the
  stream or the waiting handler.
- `Sake.Router`: Phoenix router macros for the well-known, OAuth API,
  authorize, and endpoint routes, including under a scope with a dynamic
  tenant segment.
- `Sake.Elicit` and `Sake.Progress`: ask the person for input mid-call
  (form and URL modes) and report progress or log messages, on both
  protocol eras.
- `Sake.Sampling` and `Sake.Roots`: ask the client's model to complete a
  conversation (with sampling tools from 2025-11-25) and ask for the
  client's roots, on both eras, through the same path as elicitation;
  `Sake.Input.all/2` asks several things in one round-trip.
- Tasks (`io.modelcontextprotocol/tasks`): a tool declared with `task:`
  runs in the background for a modern client that takes tasks, with
  `tasks/get`, `tasks/update` and `tasks/cancel`, input and progress
  through the task, cooperative cancellation (`Sake.Tasks.cancelled?/1`),
  `notifications/tasks` on `subscriptions/listen`, binding to the
  principal, server, OAuth client and resource that created the task (and
  to the tool's scopes on every access), a cap on each owner's live
  tasks (`max_per_principal`), and telemetry. `Sake.Tasks.Store.ETS`
  (default) and `Sake.Tasks.Store.Ecto` with `Sake.Tasks.Migration` for
  several nodes. A tool's optional `prepare/2` runs in the request before
  `execute/2`.
- MCP Apps (`io.modelcontextprotocol/ui`): `Sake.UI` declares an app's
  HTML document as a `ui://` resource with its `_meta.ui` (CSP,
  permissions, domain, border), from `render/1` (a string, iodata, or
  with `phoenix_html` a HEEx component) or an EEx template that escapes
  its output, with bundled assets inlined at compile time (`inline/1`).
  A tool links its app with `ui:` and limits its audience with
  `visibility:`. A client that declared the extension gets the tools'
  `_meta.ui`, the app-only tools and the UI resources, on both eras; any
  other client gets plain tools. The development server's issue board is
  an example app. `Sake.Client` declares the extension with `ui: true`
  and reads a tool's UI.
- A component can return `{:error, {:missing_capability, capabilities}}`
  for a `-32021` error naming the client capabilities it needs.
- `Sake.Stdio` and `mix sake.stdio`: the same server over standard input
  and output, on both eras, with concurrent requests, cancellation,
  progress and log notifications, elicitation, sampling and roots,
  subscriptions, tasks, and shutdown when standard input closes.
- `Sake.Middleware`: host code around a server's calls, declared on the
  server with `middleware event, plugs` (Plug-style modules with
  `init/1` and `call/2`, after Lotus's middleware). Events
  `:before_request` (every method), `:after_list` (the four lists),
  `:before_call`/`:after_call` (tools, a task's when it ends),
  `:before_read`/`:after_read` and `:before_get`/`:after_get`, with
  documented payloads; a `before_` plug may rewrite the arguments or
  parameters and an `after_` plug the result, and `:assigns` carries a
  decision to the later plugs and to the component (`ctx.assigns`). An
  `:after_list` plug that hides a component hides it from calls, reads,
  prompts, completions and subscriptions too, and makes lists
  `cacheScope: "private"`. A halt's reason maps to a small vocabulary
  (`:not_found`, `:forbidden`, `{:forbidden, scopes}` with its 403 and
  challenge, `{:error, message}`, `{:tool_error, message}`); any other
  reason is refused without saying why, and a plug that raises halts as
  a logged `-32603`. Both eras, every transport. Halts emit
  `[:sake, :middleware, :halt]` and mark the request's span. The
  development server logs its tool calls with one. See
  `guides/middleware.md`.
- Composing servers: `mount MyApp.MCP.Billing, prefix: "billing", scope:
  "billing"` makes another `Sake.Server`'s tools, resources and prompts
  the server's own, at any depth. Names take the prefix and an underscore
  (`billing_create_invoice`), URIs take it after the scheme
  (`invoice://billing/{id}`, `ui://billing/board`, with the linking
  tool's `_meta.ui` renamed too); names are checked for duplicates
  across all mounted servers at compile time. Instructions, scopes,
  extensions and capabilities merge; a mounted server's `ttl` bounds its
  components. Its middleware still runs around its components, inside
  the parent's (outermost first before a call, innermost first after
  it), and sees them by the names it gave them; its components see
  their own server in `ctx.server`, and its broadcasts reach the
  parent's clients with renamed URIs. See `guides/composing.md`.
- `Sake.Proxy`: another MCP server's tools, resources and prompts,
  served (or mounted) as the server's own and forwarded with
  `Sake.Client`, over HTTP or to a stdio subprocess, to and from either
  era. Upstream sessions per principal and credential, with a fixed
  token, the client's own authorization, or a `credentials/1` callback
  that lets each user act as themselves upstream; a refused session is
  opened again once. `only`/`except` filters, a `scope` and a per-name
  `scopes` map, and middleware decide what each principal sees. Lists
  cached by the upstream's `ttlMs`; progress and log messages, and
  elicitation, sampling and roots requests forwarded in every era
  combination, with the upstream's `requestState` carried inside the
  proxy's own, signed and bound to the principal; an upstream's task
  re-issued as the proxy's own; list changes and subscribed resource
  updates followed upstream and broadcast, renamed under a mount's
  prefix. Upstream names never shadow local ones, and upstream
  definitions are validated. See `guides/composing.md`.
- `config :sake, :json_library`: the library Sake encodes the host's data
  with, `JSON` (the default) or `Jason` (for structs that derive
  `Jason.Encoder`, such as many Ecto schemas), or any module with
  `encode!/1` and `encode_to_iodata!/1`, checked when Sake starts. A
  struct the library cannot encode raises with a pointer to the setting.
  Decoding, tokens and OAuth responses always use `JSON`.

### Authorization

- An OAuth 2.1 authorization server on the host application's own login:
  bearer token validation, `/.well-known` discovery, Client ID Metadata
  Document support, dynamic client registration (RFC 7591, its unused
  clients pruned after `unused_client_ttl`), the authorize/consent flow,
  the token endpoint (authorization code + PKCE, refresh token rotation
  with reuse detection and family revocation, and a replayed code
  revoking its family atomically with its issuance), and revocation
  (RFC 7009). Consent is remembered per person, client and resource; a
  subject module's optional `authorize_resource?/2` refuses a tenant the
  person does not belong to, when authorizing and on every refresh.
  Works under a generated Phoenix endpoint (its parsed body, its
  `protect_from_forgery`).
- `Sake.Auth.Store.ETS` (development) and `Sake.Auth.Store.Ecto`
  (production, with `Sake.Auth.Migration`) token/client/code/consent
  stores, plus a grants API for a settings page and `Sake.Auth.prune/1`
  for expired rows.
- The authorization extensions on the authorization server. The client
  credentials grant (`io.modelcontextprotocol/oauth-client-credentials`)
  for machine clients the host registers with
  `Sake.Auth.Clients.create/2` (a secret, or public keys for
  `private_key_jwt`), acting as the principal the subject module's
  `client_principal/1` names, with tokens that have no subject. The JWT
  bearer grant (RFC 7523) for `trusted_issuers:` (`Sake.Auth.TrustedIssuer`):
  an enterprise identity provider's ID-JAG
  (`io.modelcontextprotocol/enterprise-managed-authorization`), verified
  for its type, issuer, audience, client, resource, expiry and single use,
  or a workload identity token, mapped to an account by the subject
  module's `assertion_principal/2`; a grant may stay valid for no longer
  than its issuer's `max_lifetime:` (five minutes for an ID-JAG, an hour
  for a workload token, by default), and a client assertion for no longer
  than `max_assertion_lifetime:` (five minutes). Neither grant issues a
  refresh token; key sets are fetched and cached, `jti`s are remembered
  against replay, and the metadata advertises only what is configured.
  An endpoint with `auth: true` advertises the extensions of the grants
  offered in the `extensions` of its capabilities (`server/discover` and
  the legacy `initialize` result). Signed JWTs need the optional `jose`
  dependency.
- Single-use JWTs (client assertions, JWT grants, DPoP proofs) are
  remembered in the replay store, the `Sake` child's `replay:` (by
  default the `auth:` store): with `Sake.Auth.Store.Ecto`, a table every
  node of a cluster shares.
- DPoP (RFC 9449, SEP-1932), sender-constrained tokens, on both sides and
  both eras. The authorization server binds the tokens of a request that
  carries a proof to the proof's key (`token_type: DPoP`, the key's
  RFC 7638 thumbprint kept as the token's `jkt`), on every grant; a
  public client's refresh token is bound too, a confidential client's
  stays bound to its credentials. The MCP endpoint takes a bound token
  only with the `DPoP` scheme and a proof for that request (method, URL,
  token hash, key, age, single use), and refuses it as a bearer token;
  its 401 challenges both schemes. With `dpop: [nonce: true]` both
  require stateless server nonces (`use_dpop_nonce`, `DPoP-Nonce`). The
  metadata lists `dpop_signing_alg_values_supported`. The client (`dpop:`
  in `auth:`, `:auto` by default) asks for bound tokens when the
  authorization server offers DPoP, with one P-256 key per authorization
  kept with the token (as PEM, in the store too), sends a proof with
  every token request and every MCP request (POST, the legacy GET stream
  and DELETE), keeps a refresh on the same key, and answers nonce
  challenges from both servers without counting them as authorizations.
  `dpop: [required: true]` takes bound tokens only (proof-less token
  requests and the Bearer scheme are refused, the resource metadata says
  `dpop_bound_access_tokens_required`, and a client that cannot use DPoP
  stops with `{:dpop_required, reason}`); a client registered with
  `dpop_bound_access_tokens` (RFC 9449 §5.2) gets the same for itself. A
  `Sake.Proxy` gets it through `connect: [auth: ...]`. DPoP needs the
  optional `jose` dependency; without it the server neither offers nor
  accepts it and the client never uses it.
- `Sake.Auth.External`: an endpoint whose tokens come from an
  authorization server Sake does not run, an in-app provider
  (ExOauth2Provider, Boruta) or an identity provider (Keycloak, Auth0,
  Okta, Entra ID, ...), named in `external_auth:` of the `Sake` child and
  on the endpoint (`auth: :keycloak`); `Sake.Auth` is then not needed, or
  runs side by side for other endpoints (`resources:` says which path is
  whose). Tokens are verified as JWT access tokens (RFC 9068: signature
  with the issuer's keys from `jwks:`, `jwks_uri:` or its metadata, with
  one refetch for an unknown key ID; `iss`, `aud`, `exp`, `nbf`, a
  configurable `typ`), by token introspection (RFC 7662, the resource's
  credentials, a short cache keyed by a token digest that honours
  `exp`), or by the host's `verify_token/2` callback. A token must carry
  the endpoint's URL (or a configured audience) in `aud` unless
  `audiences: :any` says otherwise. It becomes the same
  `Sake.Auth.TokenRecord` (with `issuer` and `claims`), with its
  scopes (`scope` or `scp`), its client, its subject (none for a machine
  client) and its DPoP binding (`cnf.jkt`, checked with a proof, nonces
  included); the principal is `principal:`'s, the callback's, or the
  claims. The protected resource metadata names the external issuer,
  scope checks and step-up challenges are unchanged, tasks and request
  states are bound to the issuer, and the capabilities declare only the
  extensions configured. Refusals are the telemetry event `[:sake, :auth,
  :external, :refused]` with their reason. Without `Sake.Auth`,
  `/.well-known/oauth-authorization-server` answers 404.

### Client

- `Sake.Client`: a functional client for both protocol eras, with era
  probing, elicitation via `on_input`, sampling and roots via `sampling:`
  and `roots:`, log messages at `log_level:` (and `set_log_level/2`),
  tool calls followed through tasks (and `call_tool_async/3`,
  `get_task/2`, `update_task/3`, `cancel_task/2`), MCP Apps via
  `ui: true`, and a parsed `WWW-Authenticate` challenge on a 401.
  Server-Sent Events are read with any line end the SSE spec allows, and
  `max_response_size:` (16 MiB by default) bounds a JSON body, an event
  still being received, and a stdio line.
- `Sake.Client.connect/2` launches a stdio server with
  `{:stdio, command, args}`, probing the era as the stdio transport asks;
  `on_notification:` sees a call's notifications on either transport.
- `Sake.Client.request/4` returns a result as the server sent it (an
  input-required result, a task), and `Sake.Client.listen/3` follows a
  server's list changes and resource updates on both eras. An answering
  function may throw to abandon a legacy call; a stdio session's
  requests go out under ids of the transport's own. A legacy GET stream
  sends a comment as soon as it opens.
- `Sake.Client.Auth`: with `auth:`, the client runs the MCP authorization
  flow itself on a 401: protected resource metadata (RFC 9728, from the
  challenge or the well-known URIs) checked against the endpoint,
  authorization server metadata (RFC 8414 and OpenID Connect Discovery,
  issuer validated), pre-registered credentials bound to their issuer, a
  Client ID Metadata Document, or dynamic registration (RFC 7591, with
  `application_type`), the authorization code with PKCE S256, `state`,
  `resource` (RFC 8707) and `iss` validation (RFC 9207), token endpoint
  authentication (`client_secret_basic`, `client_secret_post`, `none`),
  refresh before expiry and on a 401, step-up on a 403
  `insufficient_scope` with a retry limit, and the 2025-03-26 fallbacks.
  The interactive step is pluggable (`Sake.Client.Auth.Browser` with a
  loopback listener, `Sake.Client.Auth.Headless`), and so is token
  persistence (`Sake.Client.Auth.Store`).
- `Sake.Client.Auth` runs the grants without a person too: `grant:
  :client_credentials` (`client_secret_basic`, `client_secret_post`,
  `private_key_jwt` or `client_secret_jwt`), `grant: :jwt_bearer` (a
  workload's JWT) and `grant: :enterprise` (the RFC 8693 token exchange
  of an ID token for an ID-JAG at the identity provider, then the JWT
  bearer grant), renewing an expiring token by running the grant again.
  With SAML single sign-on, `grant: :enterprise` takes `saml_assertion:`
  in place of `id_token:`: the assertion is exchanged at the identity
  provider for a refresh token, and that for the ID-JAG
  (draft-ietf-oauth-identity-assertion-authz-grant §4.5); the refresh
  token is kept (in `Sake.Client.Auth.Store` too, under `{:idp, issuer}`)
  and stands in for the assertion until it expires or is refused.
  `client_secret_jwt` (RFC 7523 §2.2, HS256 over the client secret, with
  no `jose` needed) authenticates the client at the authorization server
  (`token_endpoint_auth_method: "client_secret_jwt"`, or when the server
  lists it as its only secret method) and at the identity provider. The
  authorization server does not offer `client_secret_jwt`: it keeps only
  a hash of each secret, and verifies no HMAC. `assertion_audience:`
  (`:issuer`, the default, `:token_endpoint` or a string), in `auth:`
  and in `idp:`, sets the `aud` of the client's `private_key_jwt` and
  `client_secret_jwt` assertions; `idp: [saml_scope: [...]]` is the
  `scope` of the SAML exchange (none by default). `:client_credentials` and
  `:enterprise` declare their extension in the client's capabilities
  (per request on 2026-07-28, in `initialize` on the legacy revisions).

### Testing, observability and operations

- `Sake.Test`: an in-memory client for a server's tests, on both eras.
  `Sake.Test.connect/2` gives a `Sake.Client` whose transport is the
  server itself: every request crosses as JSON into the real dispatchers
  with a real `Sake.Context`, and the calls are `Sake.Client`'s without
  the session. `scope:` sets the principal and `scopes:` a simulated
  token (a person's, or with `subject: nil` a machine client's) that the
  real scope checks gate; `on_input:`, `sampling:` and `roots:` answer
  the server, with shorter forms for tests; `assert_asked/2`,
  `assert_notification/2`, and `listen/2` with `assert_list_changed/1`
  and `assert_resource_updated/1` assert on what the server asked, sent
  and broadcast, per test, so tests can be `async: true`; tasks run in
  the background and are followed without sleeping through their poll
  interval (`await_task/3`); an exception in a component fails the test
  as it was raised. With `plug:`, the requests go over HTTP through the
  host's endpoint or router instead, with a real bearer token from
  `Sake.Test.access_token/1`. `Sake.Test.start/0` starts what Sake needs
  when the application does not. See `guides/testing.md`.
- OpenTelemetry tracing, with the optional `opentelemetry_api`, after the
  semantic conventions for MCP: a `SERVER` span for every request a
  server serves (HTTP on both eras, stdio), the child of the trace
  context in the request's `_meta` and linked to the transport's, and
  current where the component runs, so a tool's own spans and the
  client's baggage follow; an `execute_tool` span for a task's run, the
  child of the `tools/call` that started it; and a `CLIENT` span for
  every request `Sake.Client` sends, which carries the trace context in
  `_meta`. Tool arguments and results are recorded only with
  `config :sake, :opentelemetry, record_content: true`. The telemetry
  span `[:sake, :client, :request]`, for the client's operation
  durations. `guides/observability.md` lists the events and spans, and
  how to move from protocol logging to `Logger` and OpenTelemetry.
- A warning, once a node joins a cluster, for each piece of state Sake
  keeps on that node only (the ETS stores, a replay table without a
  shared store, streams without `pubsub:`), and a "Running on several
  nodes" guide.
- A development server (`mix dev`) and an end-to-end test driving the
  whole OAuth-to-tool-call flow through it.
- The official MCP conformance suite (0.2.0-alpha.12) wired into CI: the
  server and client scenarios of 2025-06-18, 2025-11-25 and 2026-07-28,
  the authorization-server scenarios against the development server's own
  authorization server, and, as a separate step, the extension scenarios.
  Its baselines list the known, documented gaps (SSE resumability, the
  client's standalone GET stream, answers sent without a request state);
  every `auth/*` client scenario, every tasks extension scenario and
  every client auth extension scenario (DPoP's included) passes.
- CI runs the tests on Elixir 1.18 (OTP 27), 1.19 (OTP 28) and 1.20
  (OTP 29).

### Security

Fixed before this release, after a review of the authorization server,
tasks and transports:

- Tasks are bound to the server, OAuth client and resource they were
  created through, and to the tool's scopes, as well as to their
  principal: the same person's token for another client, resource or
  server could read, answer or cancel a task. (#30)
- A replayed authorization code that raced the request redeeming it
  could leave a live token pair behind; issuing and revoking now meet on
  the consumed code's row. (#38)
- A multi round-trip request's signed state bound its principal by a
  short hash, so two principals could share a state; it now binds the
  full owner (principal, server, client and resource). (#47)
- A refresh now asks the subject module again: a person removed from a
  tenant, or whose account no longer loads, could renew a grant
  indefinitely. The family is revoked instead. (#48)
- An internal failure no longer sends its message to the client, which
  could carry whatever the failing code had in it: the client gets
  `"The request failed."` and an `errorId` that the log line and the
  request's span carry too. (#49)
- Single-use JWTs (client assertions, JWT grants, DPoP proofs) are
  remembered in a store every node can share, so a cluster no longer
  accepts the same JWT once per node. (#50)
- The ETS store kept an entry, never removed, for every unknown code a
  client presented. (#51)
- A JWT grant or a client assertion may stay valid only for a bounded
  time, which also bounds how long its `jti` must be remembered. (#52)
- A token request's DPoP proof is recorded only once its client is
  authenticated, so requests without credentials cannot fill the replay
  store. (#53)
- A refresh racing a reuse of the same refresh token could leave the
  new pair live; the pair is now stored under a lock that revocation
  takes too. (#55)
- `Sake.Client` bounds what one response may buffer, and reads SSE with
  every line end, so a server cannot make it grow without limit. (#57)
- Dynamically registered clients that nothing came to use are pruned,
  since registration is an unauthenticated write. (#58)
- Each owner's live tasks are capped. (#59)

## 0.1.0 (2026-10-15)

An early preview, retired; use 0.2.0.
