# Arquitetura funcional da Regra GitHub KARV

## Objetivo

A política central deve ser saudável, verificável e aplicável a todos os repositórios atuais e futuros de `KARV-LP`.

## O que este repositório faz

`KARV-LP/Regras-GitHub` é a fonte oficial de:

- governança;
- segurança;
- fluxo de trabalho;
- templates;
- checklist de adoção;
- verificação automatizada.

## O que ele não faz sozinho

Um arquivo central não bloqueia ações em outros repositórios automaticamente. Cada LP precisa adotar localmente:

1. referência à política central;
2. template de Issue;
3. template de Pull Request;
4. workflow de verificação;
5. proteção da branch `main`;
6. testes específicos do produto.

## Camadas da solução

### Camada 1 — Política central

Define o padrão mínimo obrigatório para todas as LPs.

### Camada 2 — Adoção local

Cada repositório recebe os arquivos mínimos de governança e registra suas regras técnicas próprias.

### Camada 3 — Verificação automática

Um workflow reutilizável valida, em cada Pull Request para `main`, se os arquivos obrigatórios continuam presentes.

### Camada 4 — Proteção da branch

A proteção da `main` deve exigir Pull Request e os checks aplicáveis antes do merge. Esta configuração é feita por repositório.

### Camada 5 — Aprovação humana

Mesmo com checks aprovados, merge, deploy e operações destrutivas continuam dependentes de autorização explícita do responsável KARV.

## Fluxo padrão

`Issue → branch própria → PR draft → checks → validação humana → aprovação explícita → merge → deploy autorizado separadamente`

## Implantação saudável

A implantação será gradual, um repositório por vez. Não serão alteradas simultaneamente todas as LPs sem validação do primeiro caso.

Ordem recomendada:

1. `Laptop` como piloto;
2. `karv-cloud-platform`;
3. `3D`;
4. `karv-lps`;
5. `KV_COLLAB_BLING`;
6. novos repositórios.

## Versionamento

Os repositórios consumidores não devem depender permanentemente de `@main`. Após aprovação, a política e o workflow reutilizável devem receber uma versão estável, por exemplo `v1`, e as LPs devem referenciar essa versão.

## Regra local

Cada LP pode ser mais restritiva. Nenhuma LP pode remover:

- necessidade de Issue;
- branch própria;
- Pull Request;
- validação;
- proteção de secrets;
- aprovação explícita para merge e operações de risco.
