# Segurança

## Como relatar uma vulnerabilidade

Escreva para **contato@paddocksystem.com.br** com o assunto `Segurança: conector de IA`. Não abra issue pública para falhas de segurança.

Inclua, se puder:

- o que você encontrou e o impacto que imagina;
- os passos para reproduzir;
- o horário aproximado do teste (horário de Brasília).

Respondemos em até 3 dias úteis e avisamos quando a correção estiver no ar.

## Escopo

- O servidor MCP em `https://gestao.paddocksystem.com.br/api/mcp`.
- O fluxo de login do conector (WorkOS AuthKit e a tela "Qual é o seu sistema?").

Não teste com dados de estéticas reais. Não faça testes de carga, negação de serviço ou engenharia social.

## Como o conector protege os dados

- Login com OAuth 2.1. A senha é digitada só no sistema da estética e nunca passa pela IA nem pelo conector.
- Cada chamada confere plano, mensalidade e papel do usuário antes de rodar.
- Cada ação roda como o próprio usuário no banco da estética, com as mesmas regras de acesso (RLS) do painel.
- Nenhuma ferramenta apaga dados, move dinheiro ou lê senhas e chaves de integração.
- Toda gravação fica registrada no histórico de atividades da estética.

Detalhes do tratamento de dados: [Política de Privacidade, seção Conector de IA](https://paddocksystem.com.br/privacidade#conector-ia).
