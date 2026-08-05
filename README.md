# Regras GitHub — KARV-LP

Fonte oficial das regras aplicáveis a todos os repositórios atuais e futuros da conta `KARV-LP`.

## Fluxo obrigatório

`Issue → especificação → branch própria → Pull Request em draft → checks → revisão → aprovação explícita → merge`

Merge não autoriza automaticamente deploy, produção ou operações administrativas.

## Políticas

- [`GOVERNANCE.md`](GOVERNANCE.md) — governança central.
- [`SECURITY.md`](SECURITY.md) — secrets, dados e incidentes.
- [`AI-GOVERNANCE.md`](AI-GOVERNANCE.md) — GPT, Codex, Claude e automações.
- [`docs/AI-ACCESS-MATRIX.md`](docs/AI-ACCESS-MATRIX.md) — níveis e limites de acesso.
- [`docs/ARQUITETURA-FUNCIONAL.md`](docs/ARQUITETURA-FUNCIONAL.md) — funcionamento em todas as LPs.
- [`docs/ADOPTION-CHECKLIST.md`](docs/ADOPTION-CHECKLIST.md) — implantação gradual.

## Aplicação nas LPs

Os arquivos em `templates/repository/` devem ser adaptados em cada repositório. A política central não modifica outras LPs automaticamente.

A implantação começa pelo repositório `Laptop`. Somente após validação do piloto a regra será aplicada gradualmente às demais LPs.

## Controle humano

Agentes podem planejar, revisar e implementar em branches autorizadas. Merge, deploy, produção, secrets, permissões e proteção da `main` permanecem sob controle do responsável KARV.

## Estado

Versão `v1` em elaboração na Issue #1 e no PR #2.

> Exceção de bootstrap: o primeiro README foi criado diretamente na `main` porque o repositório estava vazio. Todas as alterações posteriores seguem branch e Pull Request.