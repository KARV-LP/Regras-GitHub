# Governança GitHub — KARV-LP

**Versão:** 1.0-draft  
**Escopo:** todos os repositórios atuais e futuros sob `KARV-LP`.

## 1. Hierarquia das regras

1. Esta política central é obrigatória.
2. Cada repositório pode adicionar regras técnicas mais restritivas.
3. Uma regra local nunca pode reduzir as proteções desta política.
4. Em caso de conflito, prevalece a regra mais segura.

## 2. Fluxo obrigatório

Todo trabalho deve seguir:

`Issue → branch própria → Pull Request em draft → validação → aprovação explícita → merge`

### Exceções

- Bootstrap de repositório completamente vazio: um único commit inicial na `main`.
- Incidente crítico: branch `hotfix/`, com Issue e Pull Request criados assim que a operação permitir.

## 3. Branch `main`

- Representa somente estado aprovado e estável.
- Push direto é proibido após o bootstrap.
- Não realizar merge automático.
- Não realizar merge sem aprovação explícita do responsável KARV.
- Deploy ou publicação não são autorizados apenas pelo merge; exigem autorização quando houver impacto externo.

## 4. Issues

Criar uma Issue antes de iniciar trabalho que altere código, configuração, infraestrutura ou comportamento.

A Issue deve registrar:

- objetivo;
- escopo;
- riscos;
- critérios de conclusão;
- itens que não podem ser alterados;
- evidências necessárias.

Não é necessário criar Issue separada para cada comando pequeno pertencente ao mesmo objetivo.

## 5. Branches

Padrões permitidos:

- `feat/<descricao>` — nova funcionalidade;
- `fix/<descricao>` — correção;
- `docs/<descricao>` — documentação;
- `chore/<descricao>` — manutenção;
- `security/<descricao>` — segurança;
- `hotfix/<descricao>` — incidente crítico.

Uma branch deve atender a um único objetivo principal.

## 6. Pull Requests

- Abrir como **draft** durante execução e testes.
- Descrever alterações, riscos, testes e pendências.
- Não misturar mudanças sem relação.
- Não marcar como pronto sem validação.
- Não fazer merge sem aprovação explícita.
- Preferir squash merge para manter histórico objetivo, salvo necessidade técnica diferente.

## 7. Validação

Antes do merge:

- executar testes aplicáveis;
- validar build quando existir;
- revisar arquivos alterados;
- verificar ausência de credenciais e dados sensíveis;
- registrar evidências relevantes na Issue ou no Pull Request;
- confirmar que não houve publicação ou mutação fora do escopo.

## 8. Segurança e dados

É proibido versionar:

- senhas, tokens, chaves privadas e arquivos `.env` reais;
- licenças e códigos de ativação;
- cookies, sessões e credenciais locais;
- relatórios brutos com dados pessoais ou identificadores do equipamento;
- backups contendo dados sensíveis;
- secrets em exemplos, prints, logs ou comentários.

Usar valores fictícios, arquivos `.example` e relatórios sanitizados.

## 9. Operações destrutivas

Exigem autorização explícita antes da execução:

- exclusão de branch importante, arquivo, ambiente ou recurso;
- alteração de produção;
- merge;
- publicação ou deploy;
- rotação ou remoção de credenciais;
- mudança de visibilidade do repositório;
- alteração que possa interromper serviço ou aplicativo crítico.

## 10. Agentes de IA e automações

ChatGPT/GPT, Codex, Claude, scripts e GitHub Actions devem obedecer a `AI-GOVERNANCE.md` e às mesmas restrições aplicadas a operadores humanos.

Princípios mínimos:

- acesso seletivo aos repositórios necessários;
- menor privilégio possível;
- trabalho vinculado a uma Issue e branch própria;
- declaração de qual agente coordenou, executou e revisou;
- revisão do diff real e testes verificáveis;
- proibição de push direto na `main`;
- proibição de merge, deploy, produção ou alteração administrativa sem autorização;
- proibição de compartilhar secrets em prompts, logs, Issues ou Pull Requests;
- suspensão do acesso ao concluir a tarefa ou diante de comportamento fora do escopo.

A matriz oficial de permissões está em `docs/AI-ACCESS-MATRIX.md`.

## 11. Aplicação

Cada repositório sob `KARV-LP` deverá:

1. referenciar esta política;
2. adotar templates de Issue e Pull Request;
3. proteger a `main` quando o plano GitHub permitir;
4. manter regras locais em arquivo próprio;
5. manter `AGENTS.md` quando agentes de IA ou automações atuarem no repositório;
6. manter `CLAUDE.md` quando Claude for utilizado;
7. executar os workflows de governança e política de IA;
8. registrar exceções aprovadas e justificadas.

## 12. Mudanças nesta política

Toda alteração desta política deve ocorrer por Issue e Pull Request. A política aprovada deverá receber uma versão e um registro de mudança.