# Histórico de versões

As versões seguem o `version` do [`server.json`](server.json) e o `serverInfo.version` do servidor.

## 1.4.0 (2026-12-20)

- 84 ferramentas em 13 áreas.
- Importar planilha (clientes e veículos, produtos, serviços, atendimentos), com conferência antes de gravar.
- Gerar relatório em Excel, PDF ou CSV, entregue por link temporário.
- Enviar por e-mail ou WhatsApp (API oficial ou link pronto).
- Compras de estoque: a compra nova soma no saldo, atualiza o custo também quando registrada por gerente, e rolo de PPF vira saída no Financeiro.

## 1.3.0 (2026-12-20)

- 80 ferramentas em 12 áreas.
- Resumo do dia numa pergunta só: agenda, esteira, prontos para entregar, pendências e estoque baixo.
- Orçamento aprovado vira OS; pedido de sinal do agendamento por Pix; cobrança da OS (Pix, boleto ou cartão) e conferência do pagamento; entrega da OS.
- Clientes para chamar de volta, leads, manutenções e pós-venda.
- Compras com frete e imposto, fornecedores, ajuste de saldo e rolos de PPF; serviço incluído na OS com baixa de película.
- Ponto, escala e comissões (só administrador); edição de veículo; despesas fixas.
- Nota fiscal (NFS-e) ligada à OS paga, com prévia antes de emitir. Segue a opção do Financeiro; cancelar nota continua só no painel.

## 1.1.0 (2026-12-19)

- Primeira versão pública do conector, enviada ao diretório de conectores da Anthropic.
- 47 ferramentas em 8 áreas: empresa e serviços, clientes e veículos, agenda, ordens de serviço, orçamentos e garantias, estoque e precificação, Pessoal e Tributário, e Financeiro (opcional).
- Anotações MCP em todas as ferramentas: título, `readOnlyHint` e `destructiveHint` só nas que alteram ou cancelam dados existentes.
- Descrições das ferramentas sem instruções ao modelo; a orientação de uso fica nas instruções do servidor.
- Login por OAuth 2.1 (WorkOS AuthKit) com registro dinâmico de clientes (DCR) e documento de metadados do cliente (CIMD).
