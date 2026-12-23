<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L52     169B  `ignition` Verb Reference -->
<!--   L58     106B  `version` -->
<!--   L64     250B  `help` -->
<!--   L73     123B  `capabilities` -->
<!--   L79     127B  `diag` -->
<!--   L85     336B  `doctor` -->
<!--   L96     116B  `env` -->
<!--   L102    305B  `daemon` -->
<!--   L111    898B  `feedback` -->
<!--   L134    342B  `project-info` -->
<!--   L145    343B  `gwbk-inspect` -->
<!--   L156    548B  `resources` -->
<!--   L171    437B  `views` -->
<!--   L184    395B  `view-detail` -->
<!--   L196    393B  `windows` -->
<!--   L209    635B  `tags` -->
<!--   L225    446B  `udts` -->
<!--   L238    485B  `named-queries` -->
<!--   L252    476B  `scripts` -->
<!--   L266    600B  `scripts-search` -->
<!--   L281    479B  `alarms` -->
<!--   L295    377B  `devices` -->
<!--   L307    393B  `connections` -->
<!--   L319    551B  `io-manifest` -->
<!--   L333    351B  `io-diff` -->
<!--   L343    379B  `io-audit` -->
<!--   L355    469B  `bindings-check` -->
<!--   L368    487B  `qa` -->
<!--   L382    123B  `rules-list` -->
<!--   L388    258B  `project-diff` -->
<!--   L397    243B  `tags-diff` -->
<!--   L406    325B  `tags-stats` -->
<!--   L417    500B  `tag-export` -->
<!--   L431    812B  `tag-create` -->
<!--   L451    713B  `tag-update` -->
<!--   L470    570B  `resource-patch` -->
<!--   L485    410B  `scan` -->
<!--   L497    269B  `gw-ping` -->
<!--   L506    281B  `gw-status` -->
<!--   L515    334B  `gw-projects` -->
<!--   L525    331B  `gw-scan` -->
<!--   L535    417B  `gw-tags` -->
<!--   L547    273B  `gw-devices` -->
<!--   L556    273B  `gw-modules` -->
<!--   L565    491B  `gw-logs` -->
<!--   L578    445B  `gw-openapi` -->
<!--   L590    286B  `gw-backup-plan` -->
<!-- ======================= END NAV INDEX ======================= -->

# `ignition` Verb Reference

Generated from `ignition` v0.2.0 (46 verbs across Ring 0 and Ring 1).

Global options: `--json`, `--schema`, `--brief`, `--out-file FILE`.

## `version`

Ring 0 · read-only · Return product name and semantic version

Usage: `ignition version`

## `help`

Ring 0 · read-only · List verbs or inspect one verb schema (< 2 KB)

Usage: `ignition help [<verb>] [--search TERM] [--max N] [--json] [--schema]`

- `--search TERM` — Filter verbs by substring
- `--max N` — Maximum verbs to return

## `capabilities`

Ring 0 · read-only · Report CLI capabilities, verb counts, and rings

Usage: `ignition capabilities`

## `diag`

Ring 0 · read-only · Local Ignition install, env vars, and runtime diagnostics

Usage: `ignition diag [--brief]`

## `doctor`

Ring 0 · read-only · Check local readiness, Gateway config, and optional project

Usage: `ignition doctor [<path>] [--path PATH]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path

## `env`

Ring 0 · read-only · Probe Ring-0 environment and output guard budget

Usage: `ignition env [--brief]`

## `daemon`

Ring 0 · writes · Inspect, start, or stop the warm background daemon

Usage: `ignition daemon [status|start|stop] [--action ACT] [--idle-sec N]`

- `--action ACT` — Daemon action: status, start, or stop (also positional)
- `--idle-sec N` — Idle timeout in seconds when starting daemon

## `feedback`

Ring 0 · writes · Draft, preview, or submit redacted field feedback

Usage: `ignition feedback --draft | --note TEXT | --file FILE [--apply] [--archive] | --history | --reset-cursor`

- `--note TEXT` — Quick inline note
- `--draft` — Draft redacted report from telemetry
- `--file FILE` — Markdown report to preview/send
- `--kind K` — bug|gap|idea|opinion|praise|question
- `--title T` — Report title
- `--contact EMAIL` — Optional reply-to email
- `--archive` — Archive file after send
- `--apply` — Send over HTTPS (dry-run by default)
- `--history` — List locally sent reports
- `--reset-cursor` — Clear telemetry draft cursor
- `--workspace DIR` — Override workspace directory
- `--out FILE` — Draft output file
- `--since ISO` — Draft since timestamp
- `--all` — Ignore saved cursor
- `--max N` — Max items
- `--redact` — Compatibility no-op

## `project-info`

Ring 0 · read-only · Summarize Ignition project metadata and resource counts

Usage: `ignition project-info <path> [--path PATH]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path

## `gwbk-inspect`

Ring 0 · read-only · Inspect .gwbk Gateway Backup (8.1 IDB and 8.3 JSON)

Usage: `ignition gwbk-inspect <file.gwbk> [--path FILE]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path

## `resources`

Ring 0 · read-only · List Ignition project resources from resource.json

Usage: `ignition resources <path> [--type T] [--scope S] [--search Q] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--type TYPE` — Filter by resource type
- `--scope SCOPE` — Filter by scope (G/C/D/A)
- `--search TERM` — Substring filter on path
- `--limit N` — Max results (default 100)

## `views`

Ring 0 · read-only · List Perspective views with component and binding counts

Usage: `ignition views <path> [--search TERM] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--search TERM` — Substring filter on view path
- `--limit N` — Max views (default 100)

## `view-detail`

Ring 0 · read-only · Deep-inspect one Perspective view tree and bindings

Usage: `ignition view-detail <path> --view <viewPath>`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--view VIEW` — Perspective view path or substring

## `windows`

Ring 0 · read-only · List Vision windows and templates

Usage: `ignition windows <path> [--search TERM] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--search TERM` — Substring filter
- `--limit N` — Max results

## `tags`

Ring 0 · read-only · List and filter Ignition tags from JSON, dir, .zip, or .gwbk

Usage: `ignition tags <path> [--search Q] [--value-source S] [--type DT] [--provider P] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--search TERM` — Filter by tag name/path/OPC path
- `--value-source SRC` — Filter by valueSource (opc/memory/expr)
- `--type DT` — Filter by dataType
- `--provider PROV` — Filter by tag provider
- `--limit N` — Max tags (default 100)

## `udts`

Ring 0 · read-only · List UDT definitions (UdtType) and instances (UdtInstance)

Usage: `ignition udts <path> [--kind UdtType|UdtInstance] [--search Q]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--kind KIND` — Filter UdtType or UdtInstance
- `--search TERM` — Substring filter

## `named-queries`

Ring 0 · read-only · List Named Queries with DB, parameters, and SQL preview

Usage: `ignition named-queries <path> [--db DB] [--search Q] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--db DB` — Filter by database connection
- `--search TERM` — Filter by path or SQL
- `--limit N` — Max results

## `scripts`

Ring 0 · read-only · List Python/Jython library, event, and view scripts

Usage: `ignition scripts <path> [--kind K] [--search Q] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--kind KIND` — Filter by script kind
- `--search TERM` — Filter by path or function name
- `--limit N` — Max results

## `scripts-search`

Ring 0 · read-only · Search across scripts, Named Query SQL, and expressions

Usage: `ignition scripts-search <path> --query PATTERN [--regex] [--ignore-case] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--query PATTERN` — Substring or regex pattern (also 2nd positional)
- `--regex` — Treat pattern as regular expression
- `--ignore-case` — Case-insensitive search
- `--limit N` — Max matches (default 50)

## `alarms`

Ring 0 · read-only · List configured tag alarms, priorities, and setpoints

Usage: `ignition alarms <path> [--priority P] [--search Q] [--limit N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--priority PRI` — Filter by alarm priority
- `--search TERM` — Filter by tag/alarm/label
- `--limit N` — Max alarms

## `devices`

Ring 0 · read-only · List OPC-UA / PLC devices from 8.3 config or tag paths

Usage: `ignition devices <path> [--search TERM]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--search TERM` — Filter by device name

## `connections`

Ring 0 · read-only · List DB connections, OPC servers, and tag providers

Usage: `ignition connections <path> [--kind K]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--kind KIND` — Filter database|opc-server|tag-provider

## `io-manifest`

Ring 0 · read-only · Emit io-manifest/v1 JSON interoperable with codyte audit

Usage: `ignition io-manifest <path> [--out FILE] [--provider P] [--include-memory]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--out FILE` — Write io-manifest/v1 JSON to FILE (--apply accepted)
- `--provider PROV` — Filter by tag provider
- `--include-memory` — Include non-OPC memory/expr tags

## `io-diff`

Ring 0 · read-only · Diff two io-manifest/v1 files or Ignition sources

Usage: `ignition io-diff <baseline> <compare> [--baseline A] [--compare B]`

- `--baseline PATH` — Baseline manifest or Ignition source
- `--compare PATH` — Target manifest or Ignition source
- `--include-memory` — Include memory tags when parsing sources

## `io-audit`

Ring 0 · read-only · Audit OPC I/O tags for duplicates and missing addresses

Usage: `ignition io-audit <path> [--strict]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--strict` — Exit 1 if error findings exist

## `bindings-check`

Ring 0 · read-only · Validate Perspective tag, query, and expression bindings

Usage: `ignition bindings-check <path> [--tags FILE] [--strict]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--tags PATH` — External tags.json file to resolve against
- `--strict` — Exit 1 if error findings exist

## `qa`

Ring 0 · read-only · Run built-in Ignition QA rule pack (IGN001-IGN010)

Usage: `ignition qa <path> [--rules LIST] [--tags FILE] [--strict]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--rules CSV` — Comma-separated rule IDs to run
- `--tags PATH` — External tags.json file
- `--strict` — Exit 1 if error findings exist

## `rules-list`

Ring 0 · read-only · List all built-in Ignition QA rules with severities

Usage: `ignition rules-list`

## `project-diff`

Ring 0 · read-only · Diff two Ignition projects, .zip exports, or .gwbk archives

Usage: `ignition project-diff <left> <right> [--left A] [--right B]`

- `--left PATH` — Left project/archive
- `--right PATH` — Right project/archive

## `tags-diff`

Ring 0 · read-only · Diff two tag trees by path, dataType, OPC path, and alarms

Usage: `ignition tags-diff <left> <right> [--left A] [--right B]`

- `--left PATH` — Left tags source
- `--right PATH` — Right tags source

## `tags-stats`

Ring 0 · read-only · Compute deterministic tag, UDT, device, and alarm counts

Usage: `ignition tags-stats <path>`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path

## `tag-export`

Ring 0 · read-only · Export normalized tags as JSON or CSV

Usage: `ignition tag-export <path> [--format json|csv] [--out FILE] [--provider P]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--format FMT` — Output format: json or csv (default json)
- `--out FILE` — Write export to FILE
- `--provider PROV` — Filter by provider

## `tag-create`

Ring 0 · writes · Create atomic tag or UDT instance in tags.json (dry-run)

Usage: `ignition tag-create <tags.json> --tag PATH [--data-type DT] [--opc-item-path P] [--apply]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--tag PATH` — Tag path to create (e.g. Area1/FIT_102)
- `--data-type DT` — Ignition dataType (default Int4)
- `--value-source SRC` — opc|memory|expr
- `--opc-server SRV` — OPC server name
- `--opc-item-path OPC` — OPC item path
- `--doc TEXT` — Tag documentation
- `--udt-type TYPEID` — Create UdtInstance of TYPEID
- `--read-only` — Mark tag readOnly=true
- `--apply` — Write changes with lock and backup

## `tag-update`

Ring 0 · writes · Update fields on an existing tag in tags.json (dry-run)

Usage: `ignition tag-update <tags.json> --tag PATH [--opc-item-path P] [--set K=V] [--apply]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--tag PATH` — Existing tag path
- `--opc-item-path OPC` — New opcItemPath
- `--opc-server SRV` — New opcServer
- `--data-type DT` — New dataType
- `--doc TEXT` — New documentation
- `--value VAL` — New value
- `--set K=V` — Arbitrary property key=value (repeatable)
- `--apply` — Write changes with lock and backup

## `resource-patch`

Ring 0 · writes · Patch a JSON field in project/resource/view JSON (dry-run)

Usage: `ignition resource-patch <file.json> --key PATH --value VAL [--apply]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--key PATH` — Dot-delimited JSON key path (also --json-path)
- `--json-path PATH` — Alias for --key
- `--value VAL` — New JSON scalar value
- `--apply` — Write changes with lock and backup

## `scan`

Ring 0 · read-only · Discover Ignition projects, .gwbk, .zip, and tags.json files

Usage: `ignition scan [<dir>] [--dir DIR] [--max-depth N]`

- `--path PATH` — Project dir, .zip, .gwbk, or tags.json (also positional)
- `--file PATH` — Alias for --path
- `--dir DIR` — Alias for --path
- `--project PATH` — Alias for --path
- `--max-depth N` — Max directory recursion depth (default 4)

## `gw-ping`

Ring 1 · read-only · Ping live Ignition Gateway via /StatusPing (8.1 & 8.3)

Usage: `ignition gw-ping [--url URL] [--api-key KEY]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)

## `gw-status`

Ring 1 · read-only · Query Gateway version, edition, and state (8.3 + 8.1 fallback)

Usage: `ignition gw-status [--url URL] [--api-key KEY]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)

## `gw-projects`

Ring 1 · read-only · List projects on live Gateway (cached in warm daemon)

Usage: `ignition gw-projects [--url URL] [--api-key KEY] [--no-cache]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
- `--no-cache` — Bypass warm session cache

## `gw-scan`

Ring 1 · writes · Trigger Gateway project/config scan (dry-run until --apply)

Usage: `ignition gw-scan [--url URL] [--api-key KEY] [--apply]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
- `--apply` — Send POST scan request to Gateway

## `gw-tags`

Ring 1 · read-only · Browse Gateway tag providers or tag paths via REST API

Usage: `ignition gw-tags [--url URL] [--provider P] [--path TAGPATH] [--limit N]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
- `--provider PROV` — Tag provider name
- `--path PATH` — Tag folder path
- `--limit N` — Max items (default 100)

## `gw-devices`

Ring 1 · read-only · List live OPC-UA / PLC devices from Ignition Gateway

Usage: `ignition gw-devices [--url URL] [--api-key KEY]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)

## `gw-modules`

Ring 1 · read-only · List installed Gateway modules, versions, and health

Usage: `ignition gw-modules [--url URL] [--api-key KEY]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)

## `gw-logs`

Ring 1 · read-only · Fetch recent Gateway log entries with level/search filters

Usage: `ignition gw-logs [--url URL] [--level LVL] [--logger L] [--search Q] [--limit N]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
- `--level LVL` — Minimum log level (INFO/WARN/ERROR)
- `--logger NAME` — Filter by logger name
- `--search TERM` — Substring filter
- `--limit N` — Max entries (default 50)

## `gw-openapi`

Ring 1 · read-only · Fetch and search Ignition 8.3 OpenAPI spec (cached)

Usage: `ignition gw-openapi [--url URL] [--search TERM] [--limit N] [--no-cache]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
- `--search TERM` — Filter endpoints by path or summary
- `--limit N` — Max endpoints (default 50)
- `--no-cache` — Bypass warm OpenAPI cache

## `gw-backup-plan`

Ring 1 · read-only · Build read-only Gateway backup checklist and endpoint plan

Usage: `ignition gw-backup-plan [--url URL] [--api-key KEY]`

- `--url URL` — Gateway base URL (or IGNITION_URL)
- `--api-key KEY` — Ignition 8.3 API token (or IGNITION_API_KEY)
