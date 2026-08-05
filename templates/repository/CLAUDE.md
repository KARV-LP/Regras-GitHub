# CLAUDE.md — Instruções específicas

Este arquivo complementa `AGENTS.md`. Em caso de conflito, prevalece a regra mais segura.

## Papel recomendado

Claude pode atuar como:

- executor em branch de tarefa;
- revisor técnico independente;
- analista de arquitetura;
- responsável por documentação técnica.

O papel deve ser declarado na Issue ou no Pull Request.

## Regras

1. Leia `AGENTS.md`, `KARV-GOVERNANCE.md` e a Issue antes de alterar arquivos.
2. Trabalhe somente na branch definida para a tarefa.
3. Não faça merge, deploy, publicação ou alteração de produção.
4. Não altere secrets, environments, permissões ou proteção de branches.
5. Não execute comandos destrutivos ou irreversíveis sem autorização explícita.
6. Não use informações sensíveis em prompts, logs, commits ou comentários.
7. Não substitua testes por afirmações de confiança.
8. Informe claramente qualquer parte não executada ou não validada.

## Ao executar

- preserve o escopo definido;
- faça alterações mínimas e coerentes;
- execute os comandos aprovados em `AGENTS.md`;
- revise o diff antes de concluir;
- registre testes, riscos e pendências.

## Ao revisar

- analise o diff real;
- verifique regressões e efeitos laterais;
- confira critérios de aceite;
- questione suposições não comprovadas;
- não aprove automaticamente trabalho que você mesmo produziu sem segunda verificação.

## Saída esperada

Ao encerrar uma etapa, informe:

- arquivos alterados;
- objetivo atendido;
- testes executados;
- resultados;
- riscos remanescentes;
- itens que dependem do responsável KARV.