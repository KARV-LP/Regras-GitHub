# Governança de Agentes de IA — KARV-LP

**Versão:** 1.0-draft  
**Escopo:** ChatGPT/GPT, Codex, Claude, GitHub Actions, scripts autônomos e demais agentes que atuem nos repositórios `KARV-LP`.

## 1. Objetivo

Usar agentes de IA para elevar velocidade e qualidade sem perder rastreabilidade, segurança, revisão humana ou controle da produção.

## 2. Princípios obrigatórios

1. **Menor privilégio:** acesso somente aos repositórios e funções necessários.
2. **Escopo por tarefa:** todo agente trabalha a partir de uma Issue definida.
3. **Separação de responsabilidades:** planejamento, execução, revisão e aprovação não devem ficar concentrados silenciosamente no mesmo agente.
4. **Branch própria:** agentes nunca alteram diretamente a `main`.
5. **Revisão verificável:** alterações produzidas por IA devem ser revisadas e testadas.
6. **Controle humano:** merge, deploy, produção, secrets e permissões administrativas dependem do responsável KARV.
7. **Sem confiança implícita:** resultado convincente não substitui evidência técnica.

## 3. Papéis recomendados

| Agente | Papel principal | Papel secundário permitido |
|---|---|---|
| ChatGPT/GPT | arquitetura, especificação, coordenação e revisão | implementação em branch autorizada |
| Codex | implementação, refatoração, testes e preparação de PR | revisão técnica independente |
| Claude | implementação, análise alternativa e segunda revisão | documentação técnica |
| GitHub Actions | lint, testes, build, segurança e políticas | geração de evidências não sensíveis |
| Responsável KARV | decisão, aprovação, merge, deploy e permissões | definição de prioridade e escopo |

A distribuição pode variar por tarefa, mas deve ser declarada no Pull Request.

## 4. Permissões

### Permitido

- ler repositórios explicitamente autorizados;
- criar ou atualizar Issues;
- criar branches de tarefa;
- alterar arquivos apenas na branch autorizada;
- executar testes e builds não destrutivos;
- abrir Pull Request em draft;
- comentar riscos, falhas e recomendações;
- produzir documentação e evidências sanitizadas.

### Exige autorização explícita

- merge;
- deploy ou publicação;
- alteração de produção;
- modificação de secrets, environments ou permissões;
- alteração da proteção da `main`;
- instalação de GitHub Apps ou integrações;
- migração, remoção ou rotação de recursos;
- execução de comandos destrutivos.

### Proibido

- push direto na `main`;
- ampliar o escopo sem registrar e aprovar;
- compartilhar tokens, senhas, sessões, licenças ou dados privados;
- contornar revisão, branch protection ou checks;
- marcar tarefa como concluída sem validação;
- usar credenciais pessoais em código, prompt, log ou comentário;
- conceder acesso geral quando acesso seletivo é suficiente.

## 5. Fluxo de qualidade

`Issue → especificação → branch → implementação → testes automatizados → revisão independente → parecer final → aprovação KARV → merge → autorização separada de deploy`

Para alterações relevantes, recomenda-se que o agente que implementa não seja o único responsável pela revisão final.

## 6. Coordenação entre agentes

- Um agente deve assumir o papel de coordenador por tarefa.
- O executor deve registrar o que alterou e o que não conseguiu validar.
- O revisor deve analisar o diff real, não apenas o resumo do executor.
- Agentes não devem editar simultaneamente a mesma branch sem coordenação explícita.
- Conflitos de recomendação devem ser registrados; o responsável KARV decide.
- Toda troca de agente deve preservar Issue, branch, critérios de aceite e estado dos testes.

## 7. Secrets e dados

Agentes não recebem secrets pelo chat, Issue, PR ou arquivo versionado. Quando uma automação precisar de credencial:

- usar GitHub Secrets ou Environment Secrets;
- conceder somente a permissão necessária;
- limitar o secret ao ambiente e repositório corretos;
- preferir credenciais de curta duração quando disponíveis;
- nunca imprimir o valor em logs;
- revogar imediatamente qualquer credencial exposta.

## 8. Arquivos locais por repositório

Cada LP deverá manter:

- `KARV-GOVERNANCE.md` — vínculo com a política central;
- `AGENTS.md` — instruções comuns para qualquer agente;
- `CLAUDE.md` — instruções específicas quando Claude for utilizado;
- template de Pull Request com declaração de participação de IA;
- workflow de verificação da política.

Regras locais podem ser mais restritivas, nunca menos.

## 9. Evidência mínima no Pull Request

- Issue relacionada;
- agente coordenador;
- agentes executores e revisores;
- arquivos alterados;
- testes executados e resultados;
- riscos e itens não validados;
- confirmação de ausência de secrets;
- confirmação de que não houve merge ou deploy não autorizado.

## 10. Suspensão de acesso

O acesso de um agente deve ser removido ou reduzido quando:

- a tarefa terminar;
- o repositório não for mais necessário;
- houver comportamento fora do escopo;
- ocorrer exposição de dados;
- a integração deixar de ser utilizada;
- houver dúvida sobre a origem das credenciais.

Esta política complementa `GOVERNANCE.md` e `SECURITY.md`.