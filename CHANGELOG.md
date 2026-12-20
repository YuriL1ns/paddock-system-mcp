# Histórico de versões

As versões seguem o `version` do [`server.json`](server.json) e o `serverInfo.version` do servidor.

## 1.1.0 (2026-12-19)

- Primeira versão pública do conector, enviada ao diretório de conectores da Anthropic.
- 47 ferramentas em 8 áreas: empresa e serviços, clientes e veículos, agenda, ordens de serviço, orçamentos e garantias, estoque e precificação, Pessoal e Tributário, e Financeiro (opcional).
- Anotações MCP em todas as ferramentas: título, `readOnlyHint` e `destructiveHint` só nas que alteram ou cancelam dados existentes.
- Descrições das ferramentas sem instruções ao modelo; a orientação de uso fica nas instruções do servidor.
- Login por OAuth 2.1 (WorkOS AuthKit) com registro dinâmico de clientes (DCR) e documento de metadados do cliente (CIMD).
