# Ignition-CLI (`ignition`)

Deterministic JSON CLI and AI agent skill for **Inductive Automation Ignition 8.1 and 8.3** — offline Ring-0 inspection of filesystem projects, `.zip` exports, and `.gwbk` backups (Perspective views, Vision windows, tags, UDTs, Named Queries, scripts, alarms, `io-manifest/v1`, QA rules, dry-run authoring) plus Ring-1 live Gateway REST/OpenAPI diagnostics.

- **46 deterministic verbs** · JSON output capped <= 9.5 KB inline for AI agents
- **Safe by default:** read-only unless --apply is explicitly passed
- **Local-first:** your engineering files never leave your computer
- **Cross-discipline I/O audit:** exports io-manifest/v1 compatible with [codyte audit](https://startautomation.com.br/codyte/)

## Install (14-day free trial)

`powershell
irm https://startautomation.com.br/ignition-cli/install.ps1 | iex
`

## Quick Start

`powershell
ignition init --brief
ignition help --json
ignition help --search "<intent>"
ignition help <verb> --schema
`

## Links

- Product page (EN): https://startautomation.com.br/en/ignition-cli/
- Página do produto (PT): https://startautomation.com.br/ignition-cli/
- Full verb reference (46 verbs): https://startautomation.com.br/ignition-cli/verbos/ · [docs/VERBS.md](docs/VERBS.md)
- EULA / Licence: [LICENSE](LICENSE) · https://startautomation.com.br/ignition-cli/eula
- Versão em português: [README.pt-BR.md](README.pt-BR.md)