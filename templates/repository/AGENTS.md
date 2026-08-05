# AGENTS.md — Instruções para agentes

Este repositório segue as políticas centrais de `KARV-LP/Regras-GitHub`.

## Antes de trabalhar

1. Leia `KARV-GOVERNANCE.md` e as regras locais.
2. Confirme a Issue, o objetivo, o escopo e os critérios de aceite.
3. Identifique arquivos, serviços, ambientes e ativos protegidos.
4. Trabalhe somente na branch vinculada à tarefa.
5. Não presuma autorização para merge, deploy ou produção.

## Regras obrigatórias

- Nunca faça push direto na `main`.
- Abra ou mantenha o Pull Request em draft durante a execução.
- Não amplie o escopo sem registrar e obter aprovação.
- Não exponha secrets, tokens, licenças, dados pessoais ou logs brutos.
- Não execute comandos destrutivos sem autorização explícita.
- Não altere proteção de branches, permissões ou visibilidade.
- Não marque a tarefa como concluída sem testes ou evidência equivalente.
- Não esconda falhas, limitações ou itens não validados.

## Qualidade

- Inspecione o código e a configuração existentes antes de editar.
- Faça alterações pequenas, coerentes e reversíveis.
- Preserve compatibilidade quando ela fizer parte do escopo.
- Execute os testes aplicáveis.
- Revise o diff final completo.
- Registre riscos, decisões e evidências sanitizadas no PR.

## Coordenação

- Declare no PR qual agente coordenou, executou e revisou.
- Não edite simultaneamente a mesma branch com outro agente sem coordenação.
- Ao transferir a tarefa, informe estado, arquivos alterados, testes e pendências.
- O revisor deve verificar o diff real e não apenas o resumo do executor.

## Limites locais

Preencha ao adotar este arquivo:

### Comandos aprovados

```text
# Exemplo:
# npm ci
# npm test
# npm run build
```

### Áreas protegidas

```text
# Liste arquivos, pastas, serviços, ambientes ou aplicativos que não podem ser alterados.
```

### Validações obrigatórias

```text
# Liste testes, builds, smoke tests ou revisões exigidas antes do merge.
```

## Autoridade final

Somente o responsável KARV autoriza merge, deploy, produção, alteração de secrets e operações administrativas.