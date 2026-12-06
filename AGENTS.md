<!-- prowl-agent -->
## Prowl project context

This repo has a Prowl index of its files, symbols, and how they connect. For any
semantic or structural question -- where code is, what it does, who calls it, or
what a change touches -- **run the read-only prowl CLI first**; do not grep or
read whole files just to locate things. Prowl reindexes what changed before each
query, so answers stay current and are cited to file:line, returned in one call
instead of a grep hit list you then open files to disambiguate.

| Question | First command |
|---|---|
| Map the repository | `prowl overview` |
| Locate a feature or concept | `prowl search "<question>"` |
| Locate a named symbol | `prowl find <name>` |
| Read one symbol's source | `prowl def <name-or-id>` |
| Inspect a file's structure | `prowl outline <path>` |
| Trace who uses a symbol | `prowl references <name-or-id>` |
| Size a change's blast radius | `prowl impact <path>` |
| Inspect uncommitted work | `prowl wip` / `prowl changed` |
| Read a located line range | `prowl peek <file:start-end>` |

Keep grep for exact literal or regex text and glob for filename patterns. CLI
output is token-lean TOON by default; add --format human|toon|json|markdown. If
your harness also wires Prowl as an MCP server, the same index is reachable
there; the CLI needs no server and is the first choice.
<!-- /prowl-agent -->

<!-- prowl-agent:map -->
## Prowl project map

Auto-generated from the Prowl index, refreshed on each `overview`/`init`. Prefer retrieving from Prowl (and reading the cited files) over grepping or relying on training memory; this is the current shape of the repo.

- size: 1423 files, 28969 symbols, 45936 edges (resolved 39113, external deps 6746, unresolved 77)
- languages: go:995 tsx:149 typescript:96 markdown:62 javascript:53 bash:21 json:16 python:13
- subsystems: server(624,go) · web/src(285,tsx) · web(2,json)
- entrypoints: server/manager.go · server/server.go · server/customtool.go · server/server_mgmt.go · server/assembly.go · server/engine.go · server/conversations.go · server/task_archives.go · (+119 more)
- central files (most depended-on): web/src/i18n/index.ts · web/src/lib/utils.ts · web/src/lib/types.ts · web/src/lib/reducers/slice.ts · web/src/i18n/locales/fr.json
- read these guides first: README.md · CONTRIBUTING.md · docs/ARCHITECTURE.md

Depth on demand: `prowl find|def|outline|references <name>`, `search <text>`, `context search "<question>"`, `sketch <ui>`.
<!-- /prowl-agent:map -->
