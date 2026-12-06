# Changelog

All notable changes to velox-ui are recorded here. Entries state only what has
actually shipped (docs/design/00-overview.md's own rule); nothing here is
aspirational.

## [Unreleased]

## [0.9.3] - 2026-12-06

### Fixed

- The question rail no longer overlaps the conversation's scrollbar: it is offset by the
  scrollbar's measured width.

## [0.9.2] - 2026-12-06

### Fixed

- CI's `mypy` step failed: `ChatService._route_split` was annotated as returning
  `list[str]` while it returns SSE frames (`bytes`), and the chat listing query's type
  was spelled in a way that newer SQLAlchemy releases reject. No behaviour change.

## [0.9.1] - 2026-12-05

### Fixed

- The sidebar was unusable on phones and tablets: the rename/move/archive/delete buttons
  only appeared on hover, which touch screens do not have. Each row now has a single
  always-reachable "⋯" button opening a labelled actions menu (conversations and
  folders alike).
- Conversation and folder titles wrap to two lines before being cut, instead of
  truncating after a few characters.

## [0.9.0] - 2026-12-05

### Added

- A question rail on the right of the conversation: previous/next arrows with one tick
  per question of yours, the current one highlighted, each tick a jump to that question.
- A round scroll-to-latest button, shown whenever the view is not at the bottom.

## [0.8.1] - 2026-11-11

### Fixed

- Conversation and folder titles in the sidebar are no longer cut short by the hidden
  action buttons: those take no room until the row is hovered or focused. Hovering a
  title shows the full name as a tooltip.

## [0.8.0] - 2026-11-11

### Added

- Folders in the conversation list. The sidebar now shows a collapsible folder tree
  (subfolders included) with the chats inside each folder; unfiled chats stay below it.
  Folders can be created, renamed, deleted (their chats move to the top level, nothing is
  deleted) and starred, and starred folders and chats sort first. A chat moves into a
  folder from its row's folder picker or by dragging it onto the folder. On the archive
  shelf or under a tag filter, only folders holding matching chats are shown. The folder
  tree is built from the chats already loaded, so a large folder fills in as the list is
  scrolled. `PATCH /api/folders/{id}` now accepts `name` and/or `pinned`; migration
  `b2d7e4f19a63` adds `folder.pinned`.

### Changed

- The "All folders" dropdown filter is gone, replaced by the folder tree.

## [0.7.0] - 2026-11-05

### Added

- Context manager. A gauge above the composer shows how much of the model's window the
  next message will fill (an estimate, and only when the backend reports a window), and
  how many of the oldest messages are being left out. Opening it shows the chat's
  memory: **Compact** has the selected model write notes on what the older messages
  established, and later turns send those notes in place of the messages, keeping the
  latest exchange verbatim. Nothing is deleted. The notes can be edited or forgotten, and
  a memory made on one branch is not applied to another. New endpoints:
  `GET /api/chats/{id}/context`, `POST /api/chats/{id}/compact`,
  `PUT /api/chats/{id}/memory`; migration `8a4c1d7e5b92` adds `chat.memory` and
  `chat.memory_upto_id`.

### Fixed

- Reasoning written inline in the text (`<think>…</think>`, or only `</think>` when the
  chat template already opened the block) is now moved into the reasoning block instead
  of showing up in the answer. Text already streamed before a lone `</think>` is
  retracted from the answer and re-filed as reasoning (new `retract` stream event).

## [0.6.0] - 2026-10-27

### Added

- Send images to vision models: a paperclip button (or pasting a screenshot) attaches up
  to four PNG, JPEG, GIF or WebP images to a message. They show as thumbnails in the
  conversation and are sent again on later turns, so the model keeps seeing them. A
  model that reports no vision support refuses them with a clear error.

## [0.5.0] - 2026-10-25

### Added

- Question index: in a conversation with more than one question, a "Questions"
  button above the messages lists them and jumps straight to the one you pick.

## [0.4.0] - 2026-10-23

### Added

- Download a reply as a PDF: a button next to regenerate and copy converts the
  reply's Markdown straight to a text PDF (pdfmake, loaded on first use) — no
  browser print dialog.
- Export menu: "PDF (whole chat)" and "PDF per reply (.zip)", which makes one PDF
  per assistant reply, each with the question it answers, bundled in a ZIP.
- The sidebar can be folded away to the left (desktop), and its navigation block
  (Search, Models, …) can be folded down. Both states are remembered.

### Changed

- The export menu's PDF no longer goes through the browser's print dialog; the
  print stylesheet is gone.

### Fixed

- Pinned conversations stay at the top of the list after a chat is used or pinned.

## [0.3.0] - 2026-10-21

### Added

- Favorite models, stored per user on the server (new `favorite_model` table,
  `GET`/`PUT /api/favorite-models`).
- A star menu next to the model picker to mark favorites, with search.
- An All / Favorites switch next to the picker. "All" lists the favorites as the
  first group, then every provider; "Favorites" lists only the favorites, keeping
  the current model selectable. The choice is remembered in the browser.

## [0.2.1] - 2026-10-21

### Added

- Rename a conversation from the list: a pencil icon on each row turns the title
  into an editable field (Enter or click away saves, Esc cancels).

## [0.2.0] - 2026-10-21

### Fixed

- Page scrolling on iPhone and iPad. The document itself no longer scrolls or
  rubber-bands behind the app, the message list scrolls vertically only with
  native momentum, and scroll corrections from re-measured messages are held
  back until the finger is lifted instead of cancelling the gesture.
- Opening the on-screen keyboard on iOS no longer leaves the page scrolled.

## [0.1.11] - 2026-10-21

### Added

- Select mode in the conversation list: select all, archive selected and delete
  selected. "Select all" covers the conversations currently loaded.

### Changed

- The Re-run and Copy MD buttons are now icons at the start of each reply's
  telemetry line.

### Fixed

- Re-running the first message of a conversation branched from the end of the
  conversation instead of from the start. The completion request takes a new
  optional `from_root` field for this.

## [0.1.10] - 2026-10-21

### Added

- Re-run and Copy MD buttons under each assistant reply. Re-run sends the same prompt
  again as a new branch; Copy MD copies the reply's markdown source, not the rendered HTML.

## [0.1.9] - 2026-10-11

### Added

- Export a conversation from the header, as Markdown (`.md` download) or PDF
  (through the browser's print dialog, "Save as PDF"). The whole active branch is
  exported, including pages not yet loaded, with the system prompt at the top.

## [0.1.8] - 2026-10-08

### Changed

- The header's "System prompt" button now shows when the conversation has one: bold
  with an accent dot and a tooltip, and the panel states whether one is set.

## [0.1.7] - 2026-10-08

A conversation can carry its own system prompt.

### Added

- A system prompt bound to the conversation on screen. The new "System prompt" button
  in the header opens a panel to edit it; it is stored on the chat
  (`chat.system_prompt`, migration `4d8f2b61a7c3`), sent with every turn, and a new
  conversation always starts without one. `POST /api/chats` and
  `PATCH /api/chats/{id}` accept `system_prompt`, and `GET /api/chats/{id}` returns it.

### Fixed

- A chat started from a custom model sent that model's system prompt on the first turn
  only; it is now saved with the chat and applies to every turn.

## [0.1.6] - 2026-09-23

The README leads with the demo instead of a table, the docs are audited against
the running application, and a tagged release now builds for arm64 as well as
amd64.

### Added

- The README opens with a picture instead of a table: the social preview card as a
  banner, then an eight-second recording of a reply streaming in with the per-reply
  speed badge landing at the end. The recording is reproducible rather than a
  screencast — `scripts/record_demo.py` drives the real server and the real interface
  in a real browser, with only the model replaced by `scripts/demo_backend.py`, which
  replays Ollama's wire format at a fixed pace so the badge reports what the clip
  actually streamed. `docs/assets/` holds the output and how to regenerate it.

### Changed

- Documentation audited against the running application. The Docker Hub
  overviews now mention that a reply survives leaving the page and announces
  itself, and that desktop notifications need HTTPS; the benchmark figures are
  re-measured for 0.1.5, naming the two that moved and why. `03-http-api.md`
  marks with **○** the 23 endpoints it designs but does not yet have, checked
  against the application's own OpenAPI schema, and `01-repo-layout.md` lists
  the modules that exist rather than the ones phase 1 planned. Two documented
  paths were simply wrong: the profile endpoint is `/api/auth/me`, and the
  streaming path in the deployment and layout docs is
  `POST /api/chats/{id}/completions`.
- A `v*` tag now builds and pushes `linux/amd64,linux/arm64` by default,
  instead of amd64 only with arm64 behind an explicit `workflow_dispatch`
  input. `lordraw/velox-ui:0.1.5` and `lordraw/velox-ui-mcp-gateway:0.1.5`
  were rebuilt and republished multi-arch after the fact; every tag from here
  on ships both architectures directly.

## [0.1.5] - 2026-09-18

An upgrade no longer breaks the tab that was open when it landed.

### Fixed

- Clicking Models or Providers in a tab that had been open across an upgrade
  left a dead panel and, in the console, "failed to fetch dynamically imported
  module". Panels are loaded when first opened, from files whose names carry a
  content hash, so a page older than the server asks for names that no longer
  exist and gets a 404. The interface now reads that as "this page is out of
  date" and reloads once — a session flag stops it becoming a loop, and a panel
  that still cannot load says so with a Reload button instead. Reloading is
  cheap now that a turn belongs to the conversation rather than to the page
  (ADR-0024): the reply keeps being written and the reloaded page picks it up.

## [0.1.4] - 2026-09-18

A reply keeps being written while you look somewhere else, and says so when it
lands.

### Changed

- A turn belongs to the conversation, not to the connection reading it
  (ADR-0024). Opening another chat, reloading the page or closing a laptop no
  longer stops the model mid-answer: the turn runs as its own task, the
  response reads it, and `GET /api/chats/{id}/stream` picks a running turn back
  up — replaying it from the start, or following only what comes next.
  Stopping is now `POST /api/chats/{id}/stop`, which the stop button calls;
  before, stopping and losing a connection were the same event. A second turn
  in a conversation that already has one answers 409.

### Added

- A reply that finishes while you are in another conversation or another tab
  says so: an in-app notice and a line in the tab title, plus a system
  notification where the browser allows one. System notifications need a secure
  context, so on a plain-HTTP instance only the in-app channel appears; putting
  TLS in front of velox-ui turns the other on with no further change.

## [0.1.3] - 2026-09-17

MCP servers over every HTTP transport: legacy HTTP+SSE and transport detection
join Streamable HTTP, and a legacy server added the wrong way fails with a
clear message instead of hanging.

### Added

- MCP servers over the legacy HTTP+SSE transport (`sse`), and transport
  detection (`http_auto`), alongside Streamable HTTP (`http_sse`, unchanged).
  Servers built on the Python MCP SDK's `/sse` route could not be added before.
  Detection follows the MCP specification's backwards-compatibility procedure,
  plus the signal that SDK actually sends: 200 with an `endpoint` event rather
  than a 4xx. The legacy client refuses a message endpoint announced on another
  origin, so a server cannot redirect requests — and their credentials — to a
  different host. Imported configs follow their declared `type`; one without a
  type is detected. See ADR-0022.

### Fixed

- Adding a legacy SSE server as Streamable HTTP hung indefinitely instead of
  failing. The client read each response to its end with a per-read timeout,
  and the server's keep-alive pings reset it every 15 seconds. Both HTTP
  clients now read event streams incrementally, stop at their answer, and
  enforce one overall deadline per request; the Streamable HTTP client names a
  legacy endpoint as such when it reaches one.
- Every MCP connect and tool call left a server session open until its idle
  timeout, because velox-ui never ended the sessions it opened. Behind the MCP
  gateway each session is a server process, so each tool call left one running
  for ten minutes. The Streamable HTTP client now sends `DELETE` for its
  session on close.

## [0.1.2] - 2026-09-17

The MCP gateway runs any server named at run time, with every engine inside,
and SearXNG joins the multi-server deployment for the builtin web search.

### Changed

- `lordraw/velox-ui-mcp-gateway` now carries every MCP engine — `npx`,
  `uvx`, `python`, `bunx`, `deno` — and runs whichever server the container's
  arguments name: `command: ["npx", "-y", "discogs-mcp-server@0.5.7"]`, the
  same `command` and `args` an MCP client config already has. Adding or
  changing a server no longer means a build; the `NPM_PACKAGES` and
  `UV_TOOLS` build arguments are gone. Packages are fetched when the container
  starts, so pin versions in the command and mount a volume at `/cache`:
  measured with Discogs and JustWatch, a first start answered `tools/list` in
  13 s and 6 s, a restart with the cache in 1.3 s. Gateways run stateful by
  default and gain a `HEALTHCHECK`. Arguments starting with `--` still go to
  supergateway untouched, but servers are no longer preinstalled, so a 0.1.1
  `command: [--stdio, discogs-mcp-server, …]` must name the package through an
  engine (`npx -y discogs-mcp-server@0.5.7`). The image grows to about 640 MB
  (from about 380), almost all of it Bun, Deno and the preinstalled CPython.

### Added

- A SearXNG service in `docker-compose.mcp-multi.yml`, with
  `docker/searxng/settings.yml`, for the builtin `web_search` and `web_browse`
  tools. It sits beside the MCP gateways rather than behind one: velox-ui calls
  SearXNG directly, so an MCP wrapper would only put a second, identical search
  tool in front of the model. The settings file enables the `json` format, whose
  absence makes the official image answer the plugin with 403, and leaves the
  secret to `SEARXNG_SECRET`, without which the container exits at startup.

## [0.1.1] - 2026-09-16

Publishing: both images now reach Docker Hub from a tag, and the pipeline that
gates them runs again.

### Added

- `lordraw/velox-ui-mcp-gateway`, a companion image that runs a `stdio` MCP
  server and republishes it as Streamable HTTP. The runtime image ships no
  Node and no package manager (the frontend is compiled in a build stage, and
  ADR-0015 holds the image under 250 MB), so an MCP server published on npm or
  PyPI cannot be launched from inside it — configuring one as a `stdio` server
  failed with `No such file or directory: 'npx'`. The gateway is the other
  half of that decision: velox-ui reaches the server as an ordinary `http_sse`
  server over the network. Source in `docker/mcp-gateway/`, compose examples
  alongside it, and `docs/mcp-gateway.md` for the whole arrangement. The image
  ships with no MCP server installed; servers are added in a derived build,
  pinned.
- A release workflow (`.github/workflows/publish.yml`) that pushes both
  images to Docker Hub on a `v*` tag, or on demand for a one-off tag, and
  pushes each repository's description from `docs/dockerhub-overview*.md` in
  the same run. The 250 MB budget (ADR-0015) is checked against the loaded
  image before the push, so a release cannot exceed it quietly. Until now CI
  built and gated the image but nothing published it.
- `docker-compose.mcp.yml` and `docker-compose.mcp-multi.yml`, deployment
  variants running velox-ui with one and with two MCP servers behind gateway
  sidecars. One `supergateway` process bridges exactly one server, so N
  servers means N containers; their tools merge in velox-ui, which unions the
  caller's enabled servers (ADR-0020).

### Changed

- The Ollama host in every compose file is now `${OLLAMA_HOSTS}`, read from
  `.env` like the provider API keys, instead of an address baked into the
  committed file. Unset, it resolves to an empty value, which leaves the
  first-start autodiscovery in place rather than registering a dead host.
- `VELOX_BENCH_HEADROOM_<CASE>` grants one benchmark case a stated allowance
  over its target, for the gap between the machine a target was calibrated on
  and the machine a build runs on. A case that needs it reports `tolerated`
  rather than `pass` and is listed separately, the table keeps showing the
  declared target, and there is no global switch — so the slack stays visible
  instead of disappearing into a green build. CI grants `rss_idle` 25 MB:
  ~131 MB here, ~150.5 MB on a GitHub runner, against a 150 MB target.

### Fixed

- Every Python job in CI had failed since the runner image moved to a PEP 668
  "externally managed" interpreter: `UV_SYSTEM_PYTHON=1` sent
  `uv pip install -e .` at `/usr`, where uv refuses. Each job now builds a
  virtualenv with `uv venv` and puts it on `PATH`. Two failures behind that
  one surfaced and are fixed too: mypy could not resolve the stub-less
  `fastembed` import, and the benchmark job installed no `uvicorn`, so
  `open_chat_5k` and `ttft_overhead` reported themselves as skipped — a gate
  that passed by not running.

## [0.1.0] - 2026-09-16

The first release: all ten delivery phases of docs/design/00-overview.md, from
the skeleton to the optional plugins.

### Added

- A builtin `current_datetime` tool, so a model can check the actual date and
  time instead of answering from its training cutoff. It needs no
  configuration, which made the `velox_ui.tools` entry-point group properly
  plural: every registered plugin now contributes whatever tools its config
  supports, so enabling the group with no SearXNG address still gives you the
  date and time, and the websearch plugin offers nothing until it has one.
- Web search and browsing as model-invokable tools: a builtin `"tools"`
  plugin (ADR-0014's dormant `velox_ui.tools` entry-point group, first used
  here) over a self-hosted SearXNG instance, offering `web_search` and
  `web_browse` with no approval gate. Wired into the real tool-calling loop
  in `services/chat.py`, not just a UI button — a custom model's "Web search
  & browsing" checkbox (`CustomModel.plugins`, finally consumed by the
  frontend) resolves into `web_tools: true` on a completion request the same
  way MCP's `tool_server_ids` already works. `web_browse` is SSRF-guarded:
  every hostname and every redirect hop is checked against
  loopback/private/link-local/reserved/multicast ranges before being
  fetched. `GET /api/tools` and `POST /api/websearch` (a phase-7 stub) both
  now reflect this plugin when enabled. Web tools are offered on every chat
  once the plugin is enabled (the same global-toggle shape images/voice use),
  not only from a custom model that opted in.
- Responsive support for phones and tablets.
- Phase 10 — optional plugins, packaging, documentation. Image generation and
  voice (STT/TTS) ship as builtin entry-point plugins (ADR-0014) that are thin
  OpenAI-compatible HTTP clients (ADR-0021), disabled by default and never
  imported when off. `GET/PUT /api/plugins/{name}`, `POST
  /api/images/generate`, `POST /api/audio/transcribe`, `POST
  /api/audio/speech`. A settings page, a mic button, a speaker button and an
  image-generation panel in the interface, all hidden until their plugin is
  enabled. `CHANGELOG.md`, `CONTRIBUTING.md` and the remaining reference docs.
- `velox import mcp-config` and `POST /api/mcp/servers/import` (plus an
  "Import from JSON" box in the MCP settings panel) translate a Claude Code
  `mcpServers` config into velox-ui's own MCP server shape
  (`services/mcp_import.py`). The manual "add a server" form also gained a
  credential env-var-name field (`config.auth_env`), previously only settable
  through the API.
- Phase 9 — Open WebUI import. `velox import openwebui` reads Open WebUI's own
  chat export (not its database file), reconstructing the branching message
  tree, tags and, given a folder export, folder names. Idempotent by the
  source chat id.
- Phase 8 — MCP and tool calling. stdio and Streamable HTTP MCP clients, a
  server manager with a persisted tool cache and an approval gate
  (ADR-0020), native tool calling on the OpenAI-compatible and Anthropic
  adapters, prompt-based emulation for models without native support, and a
  bounded in-stream tool-call loop. `custom_model.tools` selects enabled MCP
  servers for a chat.
- Phase 7 — RAG. Knowledge-base collections, document upload and background
  ingest/embed jobs (ADR-0019), local ONNX (fastembed) or provider-backed
  embedders, sqlite-vec/pgvector retrieval, a debug/preview query endpoint,
  and citations streamed into chats whose custom model carries
  `knowledge_ids`.
- Phase 6 — organization, search, custom models, full multi-user. Folders,
  tags, pin/archive, FTS5/tsvector search, custom model presets and an admin
  user console, all with keyset-paginated, dialect-neutral queries.
- Phase 5 — cloud providers: Groq, OpenRouter, Mistral, NVIDIA, Cloudflare,
  Gemini, Anthropic, OpenAI. Seven speak the OpenAI protocol as presets over
  the phase-4 adapter; Anthropic is a dedicated adapter (ADR-0018).
- Phase 4 — local model management in the interface (pull with progress,
  ps/unload, advanced params) and the parametrized OpenAI-compatible adapter
  with presets. Downloads run as server-side jobs (ADR-0017); providers can
  be added from the interface with encrypted credentials; conversations open
  one page at a time.
- Phase 3 — the web interface: chat list, streaming, virtual scroll,
  markdown, tokens/second.
- Phase 2 — provider abstraction, full Ollama and llama.cpp adapters,
  streaming, persisted chat. 10.2 ms p95 TTFT overhead, verified against fake
  backends and a real Ollama host.
- Phase 1 — skeleton, configuration, database, migrations, authentication,
  the benchmark harness.

### Fixed

- The Ollama adapter never sent tools to the model. It reported
  `ToolSupport.NATIVE` from `/api/show`, so the service layer believed tools
  were offered, but `_encode_request` never put `tools` in the `/api/chat`
  body — a tool-capable model was silently given none and answered "I cannot
  browse the web". Tool results and assistant tool-call turns were not
  encoded either. Ollama's response shape also differs from OpenAI's (a call
  arrives whole rather than fragmented, arguments are an object not a string,
  no call id, and `done_reason: "stop"` even for a tool-only turn), all now
  handled. Missed until now because every tool test drove the loop through
  the `openai_compat` adapter; the native Ollama path now has contract tests
  and its own end-to-end tool-loop test.
