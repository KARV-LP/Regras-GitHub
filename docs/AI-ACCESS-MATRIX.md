# Matriz de acesso de IA — KARV-LP

Esta matriz define o nível máximo recomendado. Cada LP pode reduzir permissões conforme o risco.

## Níveis

| Nível | Capacidade | Uso recomendado |
|---|---|---|
| `A0` | Sem acesso ao repositório | agente não utilizado na tarefa |
| `A1` | Leitura do repositório selecionado | análise, arquitetura e revisão |
| `A2` | Issue, comentários e Pull Request | planejamento e coordenação |
| `A3` | Escrita somente em branch de tarefa | implementação e correção |
| `A4` | Execução de Actions sem secrets de produção | testes, lint e build |
| `A5` | Administração, secrets, merge e produção | exclusivo do responsável KARV |

## Matriz recomendada

| Operação | GPT/ChatGPT | Codex | Claude | GitHub Actions | KARV |
|---|---:|---:|---:|---:|---:|
| Ler repositório autorizado | A1 | A1 | A1 | A1 | A5 |
| Criar Issue e comentar | A2 | A2 | A2 | — | A5 |
| Criar branch e editar | A3 | A3 | A3 | — | A5 |
| Executar testes locais | A3 | A3 | A3 | — | A5 |
| Executar CI sem produção | — | — | — | A4 | A5 |
| Abrir PR em draft | A2 | A2 | A2 | — | A5 |
| Aprovar merge | — | — | — | — | A5 |
| Alterar secrets | — | — | — | somente consumo autorizado | A5 |
| Alterar branch protection | — | — | — | — | A5 |
| Deploy em produção | — | — | — | somente após autorização explícita | A5 |

## Regras de concessão

1. Autorizar repositórios individualmente; evitar acesso global à conta.
2. Conceder escrita apenas durante tarefas que realmente exigem implementação.
3. Preferir branches específicas e Pull Requests em draft.
4. Não conceder permissão administrativa para conveniência.
5. Revisar integrações periodicamente e remover acessos inativos.
6. Nunca usar conta, token ou chave compartilhada entre agentes.
7. Credenciais devem permanecer no provedor seguro correspondente, nunca no prompt.

## Perfis operacionais

### Planejamento

- GPT/ChatGPT: `A1–A2`
- Codex ou Claude: `A1`
- Sem acesso a secrets ou produção.

### Implementação

- Coordenador: `A1–A2`
- Executor: `A3`
- Revisor: `A1–A2`
- GitHub Actions: `A4`

### Infraestrutura sensível

- Agentes: análise e alteração em branch, sem aplicar.
- Actions: plan e validação sem mutações, quando possível.
- KARV: aprovação manual e operação administrativa.

### Incidente

- Reduzir acessos ao mínimo.
- Não improvisar permissões permanentes.
- Registrar comandos e efeitos.
- Restaurar o fluxo normal assim que o incidente estiver controlado.

## Critério de qualidade

Mais acesso não significa melhor resultado. Qualidade deriva de contexto correto, Issue clara, critérios de aceite, testes, revisão independente e evidência verificável.