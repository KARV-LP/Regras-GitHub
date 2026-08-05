# Política de Segurança — KARV-LP

## Dados proibidos no GitHub

Não publicar em código, Issues, Pull Requests, comentários, imagens, logs ou artefatos:

- senhas, tokens, secrets e chaves privadas;
- arquivos `.env` reais;
- licenças, códigos de ativação e credenciais de aplicativos;
- cookies, sessões e credenciais do navegador;
- dados pessoais, caminhos locais completos e nomes de usuário do Windows;
- números de série, identificadores do dispositivo e relatórios brutos do laptop;
- dados de clientes não autorizados;
- backups ou bancos de dados reais.

## Padrão seguro

- Usar placeholders como `SEU_TOKEN_AQUI`.
- Publicar apenas arquivos `.example` sem valores reais.
- Sanitizar logs e relatórios antes do commit.
- Manter arquivos locais sensíveis no `.gitignore`.
- Revogar imediatamente qualquer credencial exposta.
- Não copiar secrets para chats, Issues ou Pull Requests.

## Repositórios públicos

Antes de publicar qualquer conteúdo em repositório público, confirmar que ele não revela:

- estrutura interna sensível;
- informações comerciais reservadas;
- dados pessoais;
- detalhes de segurança que facilitem abuso;
- arquivos proprietários sem autorização.

## Incidente de segurança

1. Não repetir o secret exposto em mensagens.
2. Revogar ou rotacionar a credencial.
3. Interromper o uso da credencial antiga.
4. Registrar o incidente sem incluir o valor sensível.
5. Remover o dado do histórico quando tecnicamente necessário.
6. Validar que não houve uso indevido.

## Responsabilidade

Toda pessoa, automação ou agente de IA que opere nos repositórios `KARV-LP` deve obedecer a esta política.