# Ferramentas do conector

Lista gerada a partir do servidor (versão 1.1.0). São 47 ferramentas: 21 de leitura e 26 de escrita, das quais 18 alteram ou cancelam dados existentes.

Legenda do tipo:

- **Leitura**: só consulta.
- **Cria**: cria um registro novo e não muda o que já existe.
- **Altera**: muda ou cancela um registro existente (marcada como destrutiva no MCP).

Nenhuma ferramenta apaga dados. Todas rodam como o usuário conectado, com as permissões dele no painel.

- [Empresa e serviços](#empresa-servicos)
- [Clientes e veículos](#clientes)
- [Agenda](#agenda)
- [Ordens de serviço](#os)
- [Orçamentos e garantias](#orcamentos-garantias)
- [Estoque, etapas e precificação](#estoque)
- [Pessoal e Tributário (só administrador)](#pessoal-tributario)
- [Financeiro (opcional)](#financeiro)

<a id="empresa-servicos"></a>

## Empresa e serviços

Dados da estética e o catálogo de serviços e pacotes.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver dados da empresa**<br>`empresa_ver` | Leitura | Mostra os dados cadastrais da estética: nome, contatos, endereço e horário de atendimento. | nenhum |
| **Atualizar dados da empresa**<br>`empresa_atualizar`<br>só administrador | Altera | Altera dados cadastrais da estética. Só os campos enviados mudam. Só o administrador. | `campos`* |
| **Listar serviços e pacotes**<br>`servicos_listar` | Leitura | Lista as categorias de serviço e os pacotes ativos, com preço sugerido. Traz o id de cada pacote, usado para agendar e orçar. | `incluir_inativos` |
| **Criar ou editar pacote**<br>`pacote_salvar` | Altera | Cria um pacote de serviço (sem pacote_id) ou altera um existente (com pacote_id). Para tirar de uso, envie ativo=false. | `pacote_id`, `servico_tipo`, `nome`, `preco_sugerido`, `descricao`, `ativo` |
| **Nome e uso de categoria de serviço**<br>`categoria_servico_salvar` | Altera | As categorias de serviço são fixas no sistema. Aqui você dá o nome que aparece no painel e no site, ou tira de uso (ativa=false, só sem pacotes ativos) e põe de volta (ativa=true). Serviço novo dentro de uma categoria é um pacote. | `servico`*, `nome`, `ativa` |

<a id="clientes"></a>

## Clientes e veículos

Busca, cadastro e atualização sem duplicar (WhatsApp e placa).

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Buscar clientes**<br>`clientes_buscar` | Leitura | Procura clientes pelo nome, telefone, e-mail ou placa do veículo. Devolve no máximo 20. | `busca`*, `limite` |
| **Ver cliente**<br>`cliente_ver` | Leitura | Mostra o cadastro de um cliente com os veículos e os próximos agendamentos. | `cliente_id`* |
| **Cadastrar cliente**<br>`cliente_cadastrar` | Cria | Cadastra um cliente. Se já existir um cliente com o mesmo WhatsApp, devolve o existente em vez de duplicar. | `nome`*, `sobrenome`, `whatsapp`*, `email`, `cpf`, `endereco`, `cidade`, `estado`, `cep`, `observacoes` |
| **Atualizar cliente**<br>`cliente_atualizar` | Altera | Altera o cadastro de um cliente. Só os campos enviados mudam. | `cliente_id`*, `campos`* |
| **Cadastrar veículo**<br>`veiculo_cadastrar` | Cria | Cadastra um veículo de um cliente. Se a placa já estiver com esse cliente, devolve o existente. | `cliente_id`*, `modelo`*, `marca`, `placa`, `ano`, `cor`, `categoria` |

<a id="agenda"></a>

## Agenda

Horários livres, agendamentos, confirmação (abre a OS) e cancelamento.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver a agenda**<br>`agenda_listar` | Leitura | Lista os agendamentos entre duas datas (até 31 dias). | `de`*, `ate`*, `incluir_cancelados` |
| **Horários vagos**<br>`horarios_livres` | Leitura | Mostra os horários vagos de um dia (ou de alguns dias seguidos), pelo expediente da estética, vagas simultâneas, bloqueios, feriados e agendamentos já marcados. | `data`*, `dias`, `duracao_minutos` |
| **Criar agendamento**<br>`agendamento_criar` | Cria | Cria um agendamento para um cliente já cadastrado. Nasce 'solicitado'; com confirmar=true já nasce confirmado e com a OS aberta na esteira (como na confirmação de agendamento). | `cliente_id`*, `veiculo_id`, `data`*, `horario`*, `tipo`, `servicos`*, `duracao_minutos`, `observacoes`, `confirmar` |
| **Remarcar ou alterar agendamento**<br>`agendamento_atualizar` | Altera | Muda data, horário, serviços ou observações de um agendamento ainda 'solicitado' e sem OS. | `agendamento_id`*, `data`, `horario`, `servicos`, `observacoes` |
| **Confirmar agendamento**<br>`agendamento_confirmar` | Altera | Confirma um agendamento 'solicitado' e abre a OS dele na esteira (coluna Chegada), com os serviços do agendamento. O agendamento precisa ter cliente cadastrado. | `agendamento_id`* |
| **Cancelar agendamento**<br>`agendamento_cancelar` | Altera | Cancela um agendamento solicitado ou confirmado. Se a OS dele ainda está em Chegada, ela é cancelada junto. Agendamento com sinal pago não é cancelado por aqui (há devolução ou crédito): faça pelo painel. | `agendamento_id`*, `motivo` |

<a id="os"></a>

## Ordens de serviço

Esteira da OS, checklist, link de fotos e link público de acompanhamento para o cliente.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Listar ordens de serviço**<br>`os_listar` | Leitura | Lista OS. Sem status, mostra as em andamento (não entregues nem canceladas). Filtros opcionais por período de abertura e cliente. | `status`, `de`, `ate`, `cliente_id`, `limite` |
| **Ver ordem de serviço**<br>`os_ver` | Leitura | Mostra uma OS (pelo id ou pelo número): cliente, veículo, serviços, valores, pagamento, checklist e link público. | `os_id`, `numero` |
| **Mover ou alterar OS**<br>`os_atualizar` | Altera | Move a OS na esteira (status) e altera observações e km de entrada. Entregar (que envolve pagamento) e cancelar ficam no painel. | `os_id`*, `status`, `observacoes`, `km_entrada` |
| **Ver checklist da OS**<br>`os_checklist_ver` | Leitura | Mostra os itens do checklist da OS (entrada e depois), o que está marcado, observações e quantas fotos cada item tem. | `os_id`*, `fase` |
| **Preencher checklist da OS**<br>`os_checklist_marcar` | Altera | Marca itens do checklist (ok e observação) pelo item_id, ou cria item novo (sem item_id, com categoria e item). Não recebe fotos. | `os_id`*, `itens`* |
| **Link para anexar fotos**<br>`os_link_fotos` | Leitura | Devolve o link do checklist da OS no painel. Aberto no celular, a pessoa tira as fotos ou escolhe da galeria e elas entram direto no checklist (a IA não recebe nem envia arquivos de foto). | `os_id`* |
| **Link público para o cliente**<br>`os_link_cliente` | Cria | Gera (ou reaproveita) o link público da OS, onde o cliente vê as fotos do checklist, acompanha as etapas e dá ciência do registro de entrada. Devolve o link, a mensagem pronta (modelo da estética) e um link do WhatsApp para enviar. | `os_id`*, `modelo` |

<a id="orcamentos-garantias"></a>

## Orçamentos e garantias

Orçamento no padrão da estética e certificado de garantia com link do termo.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Listar orçamentos**<br>`orcamentos_listar` | Leitura | Lista orçamentos recentes, com busca por cliente, veículo, placa ou número. | `busca`, `status`, `limite` |
| **Ver orçamento**<br>`orcamento_ver` | Leitura | Mostra um orçamento (pelo id ou número) com os itens. | `orcamento_id`, `numero` |
| **Criar orçamento**<br>`orcamento_criar` | Cria | Cria um orçamento no padrão da estética. Cliente: cliente_id (cadastrado), cliente_novo (cadastra na hora, sem duplicar pelo WhatsApp) ou só cliente_nome. Veículo: veiculo_id, veiculo_novo (cadastra no cliente) ou veiculo_descricao. Item com pacote_id usa nome, descrição e preço do pacote; sem descrição no pacote, lista as etapas. A descrição do item pode detalhar produtos, linha, acabamento e garantia; valor no item substitui o do pacote. Desconto em percentual ou em valor sobre o total. | `cliente_id`, `cliente_novo`, `cliente_nome`, `veiculo_id`, `veiculo_novo`, `veiculo_descricao`, `placa`, `chassi`, `contato`, `itens`*, `data_orcamento`, `validade_dias`, `status`, `observacoes`, `desconto_tipo`, `desconto_valor` |
| **Alterar orçamento**<br>`orcamento_atualizar` | Altera | Muda status (rascunho, enviado, aprovado, recusado), validade, data, contato, placa, chassi, observações e desconto. 'itens', quando enviado, SUBSTITUI os itens (mesmas regras da criação do orçamento) e recalcula o total. | `orcamento_id`*, `status`, `data_orcamento`, `validade_dias`, `contato`, `placa`, `chassi`, `observacoes`, `desconto_tipo`, `desconto_valor`, `itens` |
| **Listar certificados de garantia**<br>`garantias_listar` | Leitura | Lista certificados de garantia de PPF, com busca por cliente, veículo, placa, chassi ou lote. | `busca`, `limite` |
| **Criar certificado de garantia**<br>`garantia_criar` | Cria | Cria o certificado de garantia do PPF e devolve o link público do termo, a mensagem pronta e o link do WhatsApp para o cliente. Cliente e veículo: cadastrado, novo (cadastra na hora) ou só o nome. Técnico pelo nome (tecnico_nome) ou id. Sem garantia_anos, usa o mesmo prazo do último certificado com esse tipo de PPF. | `cliente_id`, `cliente_novo`, `cliente_nome`, `contato`, `veiculo_id`, `veiculo_novo`, `veiculo_descricao`, `placa`, `chassi`, `os_id`, `ppf_tipo`*, `garantia_anos`, `lote`, `data_instalacao`, `tecnico_id`, `tecnico_nome`, `observacoes` |

<a id="estoque"></a>

## Estoque, etapas e precificação

Produtos e insumos, etapas de serviço com custo e a conta da precificação.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver estoque**<br>`estoque_listar` | Leitura | Lista produtos e insumos com saldo, custo, mínimo e categoria. Também devolve as categorias do estoque. | `busca`, `tipo`, `categoria_id`, `abaixo_do_minimo`, `incluir_inativos`, `limite` |
| **Cadastrar ou editar produto/insumo**<br>`produto_salvar` | Altera | Cadastra um produto ou insumo do estoque (sem produto_id) ou altera um existente. Para criar: nome, tipo e unidade. A entrada de quantidade (compra) é feita no painel, em Estoque → Entradas. | `produto_id`, `nome`, `marca`, `sku`, `descricao`, `categoria_id`, `tipo`, `unidade`, `custo_unitario`, `estoque_minimo`, `forma_uso`, `rendimento`, `minutos_por_uso`, `ativo`, `observacoes` |
| **Cadastrar ou renomear categoria do estoque**<br>`estoque_categoria_salvar` | Altera | Cria uma categoria de produtos do estoque (sem categoria_id) ou renomeia uma existente. Se já existe com o mesmo nome, devolve a existente. | `categoria_id`, `nome`*, `descricao` |
| **Ver etapas de serviço**<br>`etapas_listar` | Leitura | Lista as etapas de serviço (fichas técnicas) com insumos, a que serviço/pacote estão ligadas e o custo de cada uma. Com etapa_id, mostra uma etapa completa, com o procedimento. | `etapa_id`, `servico`, `pacote_id`, `incluir_inativas` |
| **Cadastrar ou editar etapa de serviço**<br>`etapa_salvar` | Altera | Cria uma etapa (sem etapa_id; nome obrigatório) ou altera uma existente. 'insumos', quando enviado, SUBSTITUI a lista de insumos da etapa (quantidade na forma de uso do produto: ml/un/m, usos ou minutos). 'vinculos', quando enviado, SUBSTITUI a que serviço ou pacote a etapa pertence (sem pacote_id = vale para todos os pacotes da categoria). A baixa de estoque da OS segue essas ligações. | `etapa_id`, `nome`, `descricao`, `procedimento`, `tempo_min`, `colaboradores`, `agua_litros`, `energia_kwh`, `outros_custos`, `ordem`, `ativo`, `insumos`, `vinculos` |
| **Consultar precificação**<br>`precificacao_consultar` | Leitura | Calcula, como a tela Precificação, o custo de cada pacote (insumos, mão de obra, ferramentas, água, energia, PPF, rateio dos fixos), o preço sugerido pela margem desejada e a margem real do preço atual. Também devolve os parâmetros usados. | `pacote_id`, `servico`, `preco_para_empresa`, `arredondar_para` |
| **Alterar parâmetros de custo e preço**<br>`precificacao_parametros_atualizar`<br>só administrador | Altera | Altera valor-hora, água, energia, custos fixos, impostos, taxas, comissão e margem desejada da precificação. Só o administrador. | `campos`* |

<a id="pessoal-tributario"></a>

## Pessoal e Tributário (só administrador)

Equipe, contratos, férias e configuração tributária.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver equipe (Pessoal)**<br>`pessoal_listar`<br>só administrador | Leitura | Lista as pessoas da equipe com cargo, admissão, contrato vigente (tipo, valor, horas) e férias lançadas. Só o administrador. | `incluir_inativos` |
| **Cadastrar ou editar pessoa da equipe**<br>`pessoa_salvar`<br>só administrador | Altera | Cadastra uma pessoa (sem pessoa_id; nome e contrato obrigatórios) ou altera o cadastro. Não muda salário nem tipo de contrato de quem já existe (isso é um contrato novo). Só o administrador. | `pessoa_id`, `nome`, `cargo`, `executa_servico`, `data_admissao`, `data_desligamento`, `ativo`, `observacoes`, `contrato` |
| **Novo contrato (reajuste)**<br>`contrato_salvar`<br>só administrador | Altera | Lança um novo contrato para a pessoa a partir de vigencia_inicio (reajuste, troca de tipo). O contrato anterior é encerrado no dia anterior, como no painel. Só o administrador. | `pessoa_id`*, `tipo`*, `valor_base`*, `dias_mes`, `beneficios`, `horas_semana`, `fator_produtivo_pct`, `vigencia_inicio`, `observacoes` |
| **Lançar férias**<br>`ferias_lancar`<br>só administrador | Cria | Lança um período de férias (1 a 30 dias) para a pessoa, com abono opcional (até 10 dias). Só o administrador. | `pessoa_id`*, `inicio`*, `fim`*, `abono_dias`, `observacoes` |
| **Ver configuração tributária**<br>`tributario_ver`<br>só administrador | Leitura | Mostra regime, alíquotas (ISS, IRPJ/CSLL, PIS/COFINS, Simples), reforma tributária (IBS/CBS por ano), split payment e encargos da folha. Só o administrador. | nenhum |
| **Alterar configuração tributária**<br>`tributario_atualizar`<br>só administrador | Altera | Altera regime e alíquotas (campos), encargos da folha (encargos) e as alíquotas de IBS/CBS de um ano (aliquota_ano). Só os campos enviados mudam. Só o administrador. | `campos`, `encargos`, `aliquota_ano` |

<a id="financeiro"></a>

## Financeiro (opcional)

Só com a opção ligada pelo administrador. Lê e registra; nunca apaga nem altera lançamento.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Resumo do financeiro (balancete e DRE)**<br>`financeiro_resumo` | Leitura | Balancete do período: entradas, saídas e saldo, totais por categoria e por forma de pagamento, contas a receber e o DRE gerencial (regime de caixa, mesma conta da aba DRE). Precisa da opção Financeiro ligada. | `de`, `ate` |
| **Ver lançamentos do financeiro**<br>`financeiro_lancamentos_listar` | Leitura | Lista os lançamentos (entradas e saídas) do período, com categoria, forma de pagamento e OS ligada. Precisa da opção Financeiro ligada. | `de`, `ate`, `tipo`, `categoria`, `busca`, `limite` |
| **Ver contas a receber**<br>`contas_receber_listar` | Leitura | Lista as OS com saldo em aberto (valor, já pago, falta pagar, cliente e WhatsApp). Precisa da opção Financeiro ligada. | `limite` |
| **Registrar pagamento de OS**<br>`os_pagamento_registrar` | Altera | Registra um pagamento (total ou parcial) numa OS, como o botão Registrar pagamento do painel: atualiza o que já foi pago e lança a entrada no Financeiro. Não passa do saldo devido. Não emite nota fiscal nem entrega a OS. Precisa da opção Financeiro ligada. | `os_id`, `numero`, `valor`*, `forma_pagamento`*, `data_pagamento`, `observacoes` |
| **Registrar lançamento no financeiro**<br>`lancamento_registrar` | Cria | Cria um lançamento novo de entrada ou saída (ex.: conta de luz, compra avulsa, receita de curso). Não é para pagamento de OS. Não altera nem apaga lançamentos. Precisa da opção Financeiro ligada. | `tipo`*, `descricao`*, `valor`*, `categoria`, `forma_pagamento`, `data_lancamento`, `competencia`, `observacoes` |

\* parâmetro obrigatório.
