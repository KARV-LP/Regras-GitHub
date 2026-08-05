# Arquitetura funcional da Regra GitHub KARV

## Objetivo

A política central deve ser saudável, verificável e aplicável a todos os repositórios atuais e futuros de `KARV-LP`.

## O que este repositório faz

`KARV-LP/Regras-GitHub` é a fonte oficial de:

- governança;
- segurança;
- governança de agentes de IA;
- fluxo de trabalho;
- templates;
- checklist de adoção;
- workflows reutilizáveis de verificação.

## O que ele não faz sozinho

Um arquivo central não bloqueia ações em outros repositórios automaticamente. Cada LP precisa adotar localmente:

1. referência à política central;
2. template de Issue;
3. template de Pull Request;
4. `AGENTS.md` e instruções específicas quando aplicáveis;
5. workflows de governança e política de IA;
6. proteção da branch `main`;
7. testes específicos do produto.

## Camadas da solução

### Camada 1 — Política central

Define o padrão mínimo obrigatório para todas as LPs.

### Camada 2 — Governança de IA

Define menor privilégio, divisão de papéis, limites de GPT, Codex, Claude e automações, além da autoridade exclusiva do responsável KARV sobre merge, produção e secrets.

### Camada 3 — Adoção local

Cada repositório recebe os arquivos mínimos de governança, declara áreas protegidas e registra comandos e testes aprovados.

### Camada 4 — Verificação automática

Workflows reutilizáveis validam, em cada Pull Request para `main`, se os arquivos obrigatórios continuam presentes, se o PR declara participação de IA e se nomes conhecidos de arquivos sensíveis não foram versionados.

### Camada 5 — Proteção da branch

A proteção da `main` deve exigir Pull Request e os checks aplicáveis antes do merge. Esta configuração é feita por repositório.

### Camada 6 — Aprovação humana

Mesmo com checks aprovados, merge, deploy, produção, secrets e operações destrutivas continuam dependentes de autorização explícita do responsável KARV.

## Fluxo padrão

`Issue → especificação → branch própria → implementação → PR draft → checks → revisão independente → aprovação KARV → merge → deploy autorizado separadamente`

## Modelo de colaboração

- **GPT/ChatGPT:** arquitetura, coordenação e revisão.
- **Codex ou Claude:** implementação e testes em branch autorizada.
- **Segundo agente:** revisão independente quando o risco justificar.
- **GitHub Actions:** validação automática sem autonomia administrativa.
- **KARV:** decisão final, merge, deploy e permissões.

O mesmo agente pode acumular funções em tarefas simples, mas isso deve ser declarado no Pull Request e não elimina revisão do diff e testes.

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

Os repositórios consumidores não devem depender permanentemente de `@main`. Após aprovação, as políticas e os workflows reutilizáveis devem receber uma versão estável, por exemplo `v1`, e as LPs devem referenciar essa versão.

## Regra local

Cada LP pode ser mais restritiva. Nenhuma LP pode remover:

- necessidade de Issue;
- branch própria;
- Pull Request;
- validação;
- proteção de secrets;
- declaração de participação de IA;
- menor privilégio para integrações;
- aprovação explícita para merge e operações de risco.
