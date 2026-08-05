# Checklist de adoção — Repositórios KARV-LP

A política central se aplica a todos os repositórios atuais e futuros da conta `KARV-LP`.

## Repositórios identificados em 5 de agosto de 2026

| Repositório | Visibilidade atual | Adoção |
|---|---:|---:|
| `karv-lps` | Privado | Pendente |
| `KV_COLLAB_BLING` | Público | Pendente |
| `3D` | Público | Pendente |
| `karv-cloud-platform` | Público | Pendente |
| `Laptop` | Público | Pendente |
| `Regras-GitHub` | Público | Em implantação |

## Checklist por repositório

### Governança base

- [ ] Referenciar `KARV-LP/Regras-GitHub` no README ou arquivo de governança.
- [ ] Criar regra local sem enfraquecer a política central.
- [ ] Proibir trabalho direto na `main` após o bootstrap.
- [ ] Adotar o fluxo Issue → branch → PR draft → validação → aprovação → merge.
- [ ] Adotar template de Pull Request.
- [ ] Adotar template de Issue.
- [ ] Configurar proteção da `main` quando disponível.

### Agentes de IA

- [ ] Criar e preencher `AGENTS.md`.
- [ ] Criar `CLAUDE.md` quando Claude for utilizado.
- [ ] Registrar comandos aprovados e áreas protegidas.
- [ ] Declarar no PR os agentes coordenador, executor e revisor.
- [ ] Limitar integrações aos repositórios necessários.
- [ ] Não conceder administração, secrets, merge ou produção a agentes.
- [ ] Adotar o workflow `KARV AI Policy`.
- [ ] Validar a transferência de contexto entre agentes.

### Segurança e operação

- [ ] Revisar `.gitignore` para dados locais e secrets.
- [ ] Revisar visibilidade pública ou privada conforme o conteúdo.
- [ ] Documentar testes obrigatórios antes do merge.
- [ ] Documentar regras de deploy e produção.
- [ ] Confirmar que logs e evidências são sanitizados.
- [ ] Confirmar que credenciais não são compartilhadas em prompts.

## Ordem recomendada de implantação

1. `Laptop` — alto risco de dados locais e scripts administrativos.
2. `karv-cloud-platform` — infraestrutura, secrets e produção.
3. `3D` — ativos, modelos e pipeline técnico.
4. `karv-lps` — repositório central privado.
5. `KV_COLLAB_BLING` — ativos e colaboração.
6. Demais repositórios futuros.

## Critério de adoção concluída

Um repositório será marcado como adotado somente quando:

- a referência à política estiver na `main`;
- os templates estiverem ativos;
- `AGENTS.md` estiver adaptado ao projeto;
- os workflows de governança e IA estiverem ativos;
- o fluxo tiver sido usado em pelo menos um Pull Request;
- as regras de segurança tiverem sido verificadas;
- as permissões das integrações tiverem sido revisadas;
- o responsável KARV tiver aprovado a implantação.