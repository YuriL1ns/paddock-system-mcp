<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/paddock-principal-fundo-escuro.png">
    <img alt="Paddock System" src="assets/paddock-principal-fundo-claro.png" width="420">
  </picture>
</p>

<h3 align="center">Conector de IA do Paddock System</h3>

<p align="center">
  Gerencie a sua estética automotiva conversando com a IA: agenda, ordens de serviço, orçamentos, garantia de PPF, estoque, compras, equipe, financeiro, nota fiscal e relatórios.
</p>

<p align="center">
  <a href="https://paddocksystem.com.br/conector-ia"><img alt="Documentação" src="https://img.shields.io/badge/documenta%C3%A7%C3%A3o-paddocksystem.com.br-0B0B0B"></a>
  <img alt="MCP remoto" src="https://img.shields.io/badge/MCP-streamable%20HTTP-6E56CF">
  <img alt="OAuth 2.1" src="https://img.shields.io/badge/login-OAuth%202.1-2E7D32">
  <img alt="Plano FULL" src="https://img.shields.io/badge/plano-FULL-C9A227">
</p>

<p align="center">
  <a href="#como-conectar">Como conectar</a> ·
  <a href="#o-que-a-ia-pode-fazer">O que a IA pode fazer</a> ·
  <a href="#seguranca">Segurança</a> ·
  <a href="#english">English</a>
</p>

---

O [Paddock System](https://paddocksystem.com.br) é o sistema de gestão para estéticas automotivas e lojas de proteção de pintura. Este conector usa o [Model Context Protocol (MCP)](https://modelcontextprotocol.io) para que o administrador ou o gerente da estética trabalhe direto no Claude ou em outro assistente compatível, com as mesmas permissões que tem no painel.

```text
https://gestao.paddocksystem.com.br/api/mcp
```

Este repositório guarda a página pública e o `server.json` do conector no [MCP Registry](https://registry.modelcontextprotocol.io). O servidor roda na infraestrutura do Paddock System; não há nada para instalar.

## Exemplos

> Quais horários eu tenho livres na sexta?

> Confirma o agendamento da Maria de amanhã e me dá o link para mandar para ela.

> Faz um orçamento de PPF full para o Civic do João, com 10% de desconto, e deixa como enviado.

> Cria a garantia do PPF da OS 213, técnico Carlos, instalado hoje.

> Quanto falta receber este mês?

> Me dá o resumo do dia: o que entra, o que está pronto para entregar e o que está acabando no estoque.

> O orçamento 152 foi aprovado. Abre a OS e pede o sinal por Pix.

> Importa esta planilha de clientes e me mostra antes o que vai entrar.

> Gera um PDF com as OS entregues em novembro e manda por e-mail para o contador.

## Requisitos

- Estética com o Paddock System no plano **FULL**, com a mensalidade em dia.
- Conta no sistema com papel de **administrador** ou **gerente**, com cadastro ativo na Equipe.
- Um assistente que aceite conectores MCP remotos com OAuth, como o Claude (site, app de computador ou celular).

## Como conectar

1. No Claude, abra **Personalizar → Conectores** e clique em **Adicionar conector personalizado**.
2. Cole o endereço `https://gestao.paddocksystem.com.br/api/mcp`.
3. Na tela "Qual é o seu sistema?", informe o endereço que você usa para entrar no painel da sua estética.
4. Entre com o seu e-mail e senha de sempre, no próprio sistema da estética.
5. Confira o que a IA poderá fazer e confirme. Você volta ao Claude já conectado.

O passo a passo completo, com projetos, Cowork e permissões das ferramentas, está em [paddocksystem.com.br/conector-ia](https://paddocksystem.com.br/conector-ia#usar).

## O que a IA pode fazer

São 84 ferramentas. As de leitura só consultam; as de escrita criam ou alteram dados e pedem confirmação no Claude. A lista completa, com o que cada uma faz e os parâmetros, está em [docs/ferramentas.md](docs/ferramentas.md).

| Área | Consultar | Criar ou alterar |
| --- | --- | --- |
| **Resumo do dia** | agenda, esteira, prontos para entregar, pendências e estoque baixo | |
| **Planilhas, relatórios e envios** | | importar planilha com conferência antes, gerar Excel, PDF ou CSV, enviar por e-mail ou WhatsApp |
| **Empresa e serviços** | dados da empresa, serviços e pacotes | pacotes, nome das categorias, dados da empresa (só administrador) |
| **Clientes e veículos** | buscar, ver cadastro | cadastrar e atualizar cliente e veículo |
| **Leads e pós-venda** | leads, manutenções, clientes para chamar de volta | cadastrar lead, programar manutenção e pós-venda |
| **Agenda** | agenda, horários vagos | criar, remarcar, confirmar (abre a OS), cancelar, pedir o sinal por Pix |
| **Ordens de serviço** | listar, ver, checklist | mover na esteira, incluir serviço, checklist, links de fotos e do cliente, entregar |
| **Orçamentos e garantias** | orçamentos, certificados | criar e alterar orçamento, aprovar e abrir a OS, criar garantia de PPF |
| **Estoque e precificação** | estoque, etapas, custo e margem | produtos, categorias, etapas com insumos, parâmetros de preço (só administrador) |
| **Compras e rolos de PPF** | fornecedores, movimentações, rolos | entrada de compra, fornecedores, ajuste de saldo, rolos de película |
| **Pessoal e Tributário** | equipe, ponto, comissões, alíquotas | só administrador: pessoas, contratos, férias, ponto, escala, comissões, tributos |
| **Financeiro** (opcional) | resumo e DRE, lançamentos, a receber, despesas fixas | registrar pagamento, gerar cobrança da OS, lançamento novo, despesa fixa |
| **Nota fiscal** (opcional) | nota da OS, notas do mês | emitir NFS-e de OS paga (com prévia), atualizar a situação |

O Financeiro e a nota fiscal vêm desligados. O administrador liga em **Configurações da empresa → Conector de IA**.

### O que o conector não faz

- Não apaga nada. Nenhuma ferramenta exclui dados.
- Não edita nem apaga lançamento do Financeiro, não cancela nota fiscal, não estorna cobrança e não transfere dinheiro.
- Não corrige ponto já batido nem fecha ou paga comissão.
- Não lê senhas, chaves de integração nem configurações de acesso.
- Não envia fotos. A ferramenta de fotos devolve o link do checklist para abrir no celular.

## Segurança

- Login com OAuth 2.1 pelo WorkOS AuthKit. A senha é digitada só no sistema da estética e não passa pela IA.
- Plano, mensalidade e papel são conferidos a cada chamada. Quem sai da equipe perde o acesso na hora.
- Cada ação roda como o próprio usuário no banco da estética, com as mesmas regras de acesso do painel.
- Toda gravação fica no histórico de atividades da estética, marcada como feita pelo conector.

Como os dados são tratados: [Política de Privacidade, seção Conector de IA](https://paddocksystem.com.br/privacidade#conector-ia).

Para relatar uma falha de segurança, veja [SECURITY.md](SECURITY.md).

## Suporte

- E-mail: [contato@paddocksystem.com.br](mailto:contato@paddocksystem.com.br)
- Documentação: [paddocksystem.com.br/conector-ia](https://paddocksystem.com.br/conector-ia)
- Mensagens de erro comuns: [SUPPORT.md](SUPPORT.md)
- Histórico de versões: [CHANGELOG.md](CHANGELOG.md)

## Neste repositório

| Arquivo | Para que serve |
| --- | --- |
| [`server.json`](server.json) | Metadados do conector no [MCP Registry](https://registry.modelcontextprotocol.io) (`com.paddocksystem/paddock-system`) |
| [`docs/ferramentas.md`](docs/ferramentas.md) | Todas as ferramentas, por área |
| [`.github/workflows/validar.yml`](.github/workflows/validar.yml) | Valida o `server.json` no registry a cada mudança |
| [`.github/workflows/publicar.yml`](.github/workflows/publicar.yml) | Publica uma versão nova no registry, acionado à mão |

---

## English

**Paddock System** is a management platform for car detailing and paint protection shops in Brazil. This remote MCP server lets a shop's admin or manager work from Claude or any MCP client with OAuth support: get a daily summary, check the schedule and free slots, confirm bookings into work orders, request deposits, follow the work order pipeline through delivery, turn approved quotes into work orders, issue PPF warranties, manage stock, purchases and PPF rolls, staff time and commissions, follow up leads and returning customers, import spreadsheets and generate Excel, PDF or CSV reports. Finance and invoicing (NFS-e) are optional and off by default.

- **Endpoint:** `https://gestao.paddocksystem.com.br/api/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 via WorkOS AuthKit, with Dynamic Client Registration and Client ID Metadata Documents
- **Access:** Paddock System FULL plan, admin or manager role
- **Safety:** every tool runs as the signed-in user under the same row-level security as the web panel; nothing can be deleted and no money is transferred
- **Tools:** 84 tools in 13 areas; see [docs/ferramentas.md](docs/ferramentas.md)
- **Registry name:** `com.paddocksystem/paddock-system`
- **Docs:** [paddocksystem.com.br/conector-ia](https://paddocksystem.com.br/conector-ia) · **Privacy:** [paddocksystem.com.br/privacidade#conector-ia](https://paddocksystem.com.br/privacidade#conector-ia) · **Support:** [contato@paddocksystem.com.br](mailto:contato@paddocksystem.com.br)

---

<p align="center">
  <sub>© 2026 Paddock System. Este repositório contém só a documentação pública e os metadados do conector; o código do sistema não é aberto.</sub>
</p>
