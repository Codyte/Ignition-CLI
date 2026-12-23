# Ignition-CLI (`ignition`)

Interface de linha de comando (CLI) em JSON determinístico e skill de agente IA para **Inductive Automation Ignition 8.1 e 8.3** — inspeção offline Ring-0 de projetos no filesystem, `.zip` e backups `.gwbk` (views Perspective, telas Vision, tags, UDTs, Named Queries, scripts, alarmes, `io-manifest/v1`, QA, autoria dry-run) e diagnósticos live Ring-1 via REST/OpenAPI do Gateway.

- **46 verbos determinísticos** · JSON limitado a <= 9,5 KB inline para agentes de IA
- **Seguro por padrão:** somente leitura até --apply explícito
- **100% local:** seus arquivos de engenharia nunca saem da sua máquina
- **Auditoria cruzada de I/O:** exporta io-manifest/v1 compatível com [codyte audit](https://startautomation.com.br/codyte/)

## Instalação (teste grátis de 14 dias)

`powershell
irm https://startautomation.com.br/ignition-cli/install.ps1 | iex
`

## Início rápido

`powershell
ignition init --brief
ignition help --json
ignition help --search "<intencao>"
ignition help <verbo> --schema
`

## Links

- Página do produto (PT): https://startautomation.com.br/ignition-cli/
- Product page (EN): https://startautomation.com.br/en/ignition-cli/
- Referência completa (46 verbos): https://startautomation.com.br/ignition-cli/verbos/ · [docs/VERBS.md](docs/VERBS.md)
- Contrato de licença (EULA): [LICENSE](LICENSE) · https://startautomation.com.br/ignition-cli/eula
- English version: [README.md](README.md)