# Ferramentas do conector

Lista gerada a partir do servidor (versão 1.4.0). São 84 ferramentas: 34 de leitura e 50 de escrita, das quais 37 alteram ou cancelam dados existentes.

Legenda do tipo:

- **Leitura**: só consulta.
- **Cria**: cria um registro novo e não muda o que já existe.
- **Altera**: muda ou cancela um registro existente (marcada como destrutiva no MCP).

Nenhuma ferramenta apaga dados. Todas rodam como o usuário conectado, com as permissões dele no painel.

- [Resumo do dia](#dia)
- [Planilhas, relatórios e envios](#planilhas-envios)
- [Empresa e serviços](#empresa-servicos)
- [Clientes e veículos](#clientes)
- [Leads, manutenções e pós-venda](#leads-posvenda)
- [Agenda](#agenda)
- [Ordens de serviço](#os)
- [Orçamentos e garantias](#orcamentos-garantias)
- [Estoque, etapas e precificação](#estoque)
- [Compras, saldo e rolos de PPF](#compras-ppf)
- [Pessoal e Tributário (só administrador)](#pessoal-tributario)
- [Financeiro (opcional)](#financeiro)
- [Nota fiscal (opcional)](#nota-fiscal)

<a id="dia"></a>

## Resumo do dia

Agenda, esteira, prontos para entregar, pendências e estoque baixo numa pergunta só.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Resumo do dia**<br>`resumo_do_dia` | Leitura | O dia da estética numa leitura só: agenda de hoje, OS em cada etapa, carros prontos e entregas atrasadas, sinais e orçamentos esperando o cliente, leads novos, retornos atrasados e produtos abaixo do mínimo. Com a opção Financeiro ligada, traz também o que entrou hoje e o que falta receber. | nenhum |

<a id="planilhas-envios"></a>

## Planilhas, relatórios e envios

Importa planilhas com conferência antes, gera Excel, PDF ou CSV para baixar e envia por e-mail ou WhatsApp.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Importar planilha**<br>`planilha_importar` | Cria | Cadastra em lote a partir de uma planilha, enviada como texto CSV com a linha de cabeçalho (até 300 linhas por vez). clientes: nome e whatsapp, mais sobrenome, e-mail, cpf, endereço, cidade, uf, cep, observações e o veículo (modelo, marca, placa, ano, cor). produtos: nome, mais marca, tipo, unidade, custo, mínimo, sku e saldo inicial. servicos: nome, mais categoria, preço e descrição. atendimentos: data, cliente, carro, serviço, forma de pagamento e valor de serviços já entregues, que viram OS entregue com o pagamento. O que já existe não é duplicado nem alterado. Sem confirmar, devolve só a conferência: o que entra, o que já existe e o que foi recusado, com a linha e o motivo. | `tipo`*, `csv`*, `ano`, `confirmar` |
| **Gerar planilha ou relatório**<br>`relatorio_gerar` | Leitura | Gera um arquivo para baixar, em planilha do Excel, PDF ou CSV, e devolve o link. Traz clientes, agenda, ordens de serviço, orçamentos do período, um orçamento só (para mandar ao cliente), tabela de serviços, estoque, compras, lançamentos e contas a receber (os dois últimos, só com a opção Financeiro ligada). O link de relatório vale 24 horas e o de orçamento, 30 dias; quem tem o link abre o arquivo. | `tipo`*, `formato`, `de`, `ate`, `orcamento_numero` |
| **Enviar e-mail**<br>`email_enviar` | Altera | Envia um e-mail em nome da estética para um cliente cadastrado ou para um endereço informado, com ou sem um arquivo gerado pelo conector em anexo. A resposta da pessoa vai para o e-mail da estética. Sem confirmar, devolve só a prévia. Se a estética não tem o envio de e-mail ligado, devolve um link que abre a mensagem pronta no programa de e-mail do usuário, e nada é enviado. | `cliente_id`, `para`, `assunto`*, `mensagem`*, `arquivo`, `confirmar` |
| **Enviar mensagem por WhatsApp**<br>`whatsapp_enviar` | Altera | Prepara ou envia uma mensagem de WhatsApp para um cliente cadastrado ou para um telefone informado, com ou sem um arquivo gerado pelo conector. Com o WhatsApp oficial conectado e o cliente tendo escrito nas últimas 24 horas, envia pelo número da estética depois da confirmação. Nos outros casos devolve o link que abre a conversa com a mensagem pronta, para o usuário tocar em enviar. | `cliente_id`, `telefone`, `mensagem`*, `arquivo`, `confirmar` |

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
| **Atualizar veículo**<br>`veiculo_atualizar` | Altera | Altera o cadastro de um veículo (placa, modelo, cor, ano, km). Só os campos enviados mudam. | `veiculo_id`*, `modelo`, `marca`, `placa`, `ano`, `cor`, `categoria`, `km_atual`, `observacoes` |

<a id="leads-posvenda"></a>

## Leads, manutenções e pós-venda

Interessados que chegaram, retornos programados, pós-venda e clientes que sumiram.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver leads**<br>`leads_listar` | Leitura | Lista os contatos interessados (site, indicação, cadastro manual) com serviço de interesse, veículo e situação, do mais novo para o mais antigo. | `status`, `busca`, `de`, `limite` |
| **Cadastrar ou atualizar lead**<br>`lead_salvar` | Altera | Cadastra um lead (sem lead_id; nome, telefone e serviço de interesse) ou atualiza um existente: situação, contato e dados. Para marcar como convertido, informe o cliente_id em que ele virou. | `lead_id`, `nome`, `telefone`, `email`, `veiculo`, `servico`, `mensagem`, `status`, `cliente_id` |
| **Ver manutenções e pós-venda**<br>`manutencoes_listar` | Leitura | Lista manutenções programadas e contatos de pós-venda com cliente, WhatsApp, veículo e data prevista. Sem status, traz os que estão em aberto. | `tipo`, `status`, `atrasadas`, `de`, `ate`, `cliente_id`, `limite` |
| **Programar manutenção ou pós-venda**<br>`manutencao_programar` | Cria | Programa uma manutenção ou um contato de pós-venda para o cliente, numa data exata (data_prevista) ou daqui a um intervalo. Com recorrente=true, a próxima nasce sozinha quando esta é realizada. Pós-venda segue o ciclo de 7, 15 e 30 dias. | `cliente_id`*, `veiculo_id`, `tipo`*, `data_prevista`, `intervalo`, `unidade`, `recorrente`, `observacoes` |
| **Atualizar manutenção ou pós-venda**<br>`manutencao_atualizar` | Altera | Muda a situação (avisado, agendado, realizado, dispensado), a data prevista ou as observações. Ao marcar realizado numa recorrente, o sistema cria a próxima. Com parar_recorrencia=true, ela deixa de se repetir. | `manutencao_id`*, `status`, `data_prevista`, `data_realizada`, `parar_recorrencia`, `observacoes` |
| **Clientes para chamar de volta**<br>`clientes_chamar_de_volta` | Leitura | Clientes que já tiveram um carro entregue e não voltam há um tempo, sem OS em andamento nem horário marcado, do mais recente para o mais antigo. Traz o último serviço e a mensagem de WhatsApp pronta. Quem não aceita mensagens fica de fora. | `dias_sem_vir`, `servico`, `limite` |

<a id="agenda"></a>

## Agenda

Horários livres, agendamentos, confirmação (abre a OS), pedido de sinal por Pix e cancelamento.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver a agenda**<br>`agenda_listar` | Leitura | Lista os agendamentos entre duas datas (até 31 dias). | `de`*, `ate`*, `incluir_cancelados` |
| **Horários vagos**<br>`horarios_livres` | Leitura | Mostra os horários vagos de um dia (ou de alguns dias seguidos), pelo expediente da estética, vagas simultâneas, bloqueios, feriados e agendamentos já marcados. | `data`*, `dias`, `duracao_minutos` |
| **Criar agendamento**<br>`agendamento_criar` | Cria | Cria um agendamento para um cliente já cadastrado. Nasce 'solicitado'; com confirmar=true já nasce confirmado e com a OS aberta na esteira (como na confirmação de agendamento). | `cliente_id`*, `veiculo_id`, `data`*, `horario`*, `tipo`, `servicos`*, `duracao_minutos`, `observacoes`, `confirmar` |
| **Remarcar ou alterar agendamento**<br>`agendamento_atualizar` | Altera | Muda data, horário, serviços ou observações de um agendamento ainda 'solicitado' e sem OS. | `agendamento_id`*, `data`, `horario`, `servicos`, `observacoes` |
| **Confirmar agendamento**<br>`agendamento_confirmar` | Altera | Confirma um agendamento 'solicitado' e abre a OS dele na esteira (coluna Chegada), com os serviços do agendamento. O agendamento precisa ter cliente cadastrado. | `agendamento_id`* |
| **Cancelar agendamento**<br>`agendamento_cancelar` | Altera | Cancela um agendamento solicitado ou confirmado. Se a OS dele ainda está em Chegada, ela é cancelada junto. Agendamento com sinal pago não é cancelado por aqui (há devolução ou crédito): faça pelo painel. | `agendamento_id`*, `motivo` |
| **Pedir o sinal do agendamento**<br>`agendamento_sinal_pedir` | Altera | Gera o pedido de sinal de um agendamento, com o link do Pix e a mensagem de WhatsApp pronta. O valor segue a regra da estética para o serviço, ou o que for informado. Sinal já pedido é reenviado com o mesmo valor, salvo se vier um modo. Conferir que o Pix caiu e marcar como pago é no painel. | `agendamento_id`*, `modo`, `valor` |

<a id="os"></a>

## Ordens de serviço

Esteira da OS até a entrega, checklist, link de fotos e link público de acompanhamento para o cliente.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Listar ordens de serviço**<br>`os_listar` | Leitura | Lista OS. Sem status, mostra as em andamento (não entregues nem canceladas). Filtros opcionais por período de abertura e cliente. | `status`, `de`, `ate`, `cliente_id`, `limite` |
| **Ver ordem de serviço**<br>`os_ver` | Leitura | Mostra uma OS (pelo id ou pelo número): cliente, veículo, serviços, valores, pagamento, checklist e link público. | `os_id`, `numero` |
| **Mover ou alterar OS**<br>`os_atualizar` | Altera | Move a OS na esteira (status) e altera observações e km de entrada. Entregar (que envolve pagamento) e cancelar ficam no painel. | `os_id`*, `status`, `observacoes`, `km_entrada` |
| **Incluir serviço na OS**<br>`os_item_incluir` | Altera | Inclui um serviço numa OS em andamento e recalcula o total. Em PPF, com o rolo e os metros, já dá baixa na película. Com cotado=true o serviço fica só como oferta, fora do total. Não muda nem tira serviço já incluído. | `os_id`, `numero`, `servico`*, `descricao`, `valor`, `pacote_id`, `cotado`, `rolo_id`, `metros` |
| **Ver checklist da OS**<br>`os_checklist_ver` | Leitura | Mostra os itens do checklist da OS (entrada e depois), o que está marcado, observações e quantas fotos cada item tem. | `os_id`*, `fase` |
| **Preencher checklist da OS**<br>`os_checklist_marcar` | Altera | Marca itens do checklist (ok e observação) pelo item_id, ou cria item novo (sem item_id, com categoria e item). Não recebe fotos. | `os_id`*, `itens`* |
| **Link para anexar fotos**<br>`os_link_fotos` | Leitura | Devolve o link do checklist da OS no painel. Aberto no celular, a pessoa tira as fotos ou escolhe da galeria e elas entram direto no checklist (a IA não recebe nem envia arquivos de foto). | `os_id`* |
| **Link público para o cliente**<br>`os_link_cliente` | Cria | Gera (ou reaproveita) o link público da OS, onde o cliente vê as fotos do checklist, acompanha as etapas e dá ciência do registro de entrada. Devolve o link, a mensagem pronta (modelo da estética) e um link do WhatsApp para enviar. | `os_id`*, `modelo` |
| **Entregar a OS**<br>`os_entregar` | Altera | Marca a OS como entregue, conclui o agendamento, dá baixa nos insumos das etapas e programa o pós-venda, como no painel. Com forma_pagamento, registra também o pagamento (precisa da opção Financeiro ligada). OS com saldo em aberto só é entregue com deixar_pendente=true. Entrega não é desfeita pelo conector. Cortesia é só no painel. | `os_id`, `numero`, `forma_pagamento`, `valor`, `data_pagamento`, `deixar_pendente`, `observacoes_pagamento` |

<a id="orcamentos-garantias"></a>

## Orçamentos e garantias

Orçamento no padrão da estética, que aprovado vira OS, e certificado de garantia com link do termo.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Listar orçamentos**<br>`orcamentos_listar` | Leitura | Lista orçamentos recentes, com busca por cliente, veículo, placa ou número. | `busca`, `status`, `limite` |
| **Ver orçamento**<br>`orcamento_ver` | Leitura | Mostra um orçamento (pelo id ou número) com os itens. | `orcamento_id`, `numero` |
| **Criar orçamento**<br>`orcamento_criar` | Cria | Cria um orçamento no padrão da estética. Cliente: cliente_id (cadastrado), cliente_novo (cadastra na hora, sem duplicar pelo WhatsApp) ou só cliente_nome. Veículo: veiculo_id, veiculo_novo (cadastra no cliente) ou veiculo_descricao. Item com pacote_id usa nome, descrição e preço do pacote; sem descrição no pacote, lista as etapas. A descrição do item pode detalhar produtos, linha, acabamento e garantia; valor no item substitui o do pacote. Desconto em percentual ou em valor sobre o total. | `cliente_id`, `cliente_novo`, `cliente_nome`, `veiculo_id`, `veiculo_novo`, `veiculo_descricao`, `placa`, `chassi`, `contato`, `itens`*, `data_orcamento`, `validade_dias`, `status`, `observacoes`, `desconto_tipo`, `desconto_valor` |
| **Alterar orçamento**<br>`orcamento_atualizar` | Altera | Muda status (rascunho, enviado, aprovado, recusado), validade, data, contato, placa, chassi, observações e desconto. 'itens', quando enviado, SUBSTITUI os itens (mesmas regras da criação do orçamento) e recalcula o total. | `orcamento_id`*, `status`, `data_orcamento`, `validade_dias`, `contato`, `placa`, `chassi`, `observacoes`, `desconto_tipo`, `desconto_valor`, `itens` |
| **Aprovar orçamento e abrir a OS**<br>`orcamento_aprovar` | Altera | Marca o orçamento como aprovado e abre a OS em Chegada com os mesmos itens, valores e desconto. Um orçamento abre uma OS só: repetir devolve a que já existe. Item com o nome de um pacote do catálogo já entra ligado ao serviço; os outros podem ser ligados em servicos. Indicado para quando o carro já chegou ou está chegando. | `orcamento_id`, `numero`, `cliente_id`, `veiculo_id`, `km_entrada`, `servicos` |
| **Listar certificados de garantia**<br>`garantias_listar` | Leitura | Lista certificados de garantia de PPF, com busca por cliente, veículo, placa, chassi ou lote. | `busca`, `limite` |
| **Criar certificado de garantia**<br>`garantia_criar` | Cria | Cria o certificado de garantia do PPF e devolve o link público do termo, a mensagem pronta e o link do WhatsApp para o cliente. Cliente e veículo: cadastrado, novo (cadastra na hora) ou só o nome. Técnico pelo nome (tecnico_nome) ou id. Sem garantia_anos, usa o mesmo prazo do último certificado com esse tipo de PPF. | `cliente_id`, `cliente_novo`, `cliente_nome`, `contato`, `veiculo_id`, `veiculo_novo`, `veiculo_descricao`, `placa`, `chassi`, `os_id`, `ppf_tipo`*, `garantia_anos`, `lote`, `data_instalacao`, `tecnico_id`, `tecnico_nome`, `observacoes` |

<a id="estoque"></a>

## Estoque, etapas e precificação

Produtos e insumos, etapas de serviço com custo e a conta da precificação.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver estoque**<br>`estoque_listar` | Leitura | Lista produtos e insumos com saldo, custo, mínimo e categoria. Na película de PPF, o saldo são os metros que restam nos rolos. Também devolve as categorias do estoque. | `busca`, `tipo`, `categoria_id`, `abaixo_do_minimo`, `incluir_inativos`, `limite` |
| **Cadastrar ou editar produto/insumo**<br>`produto_salvar` | Altera | Cadastra um produto ou insumo do estoque (sem produto_id) ou altera um existente. Para criar: nome, tipo e unidade. Aqui não entra quantidade: compra e saldo têm registro próprio. | `produto_id`, `nome`, `marca`, `sku`, `descricao`, `categoria_id`, `tipo`, `unidade`, `custo_unitario`, `preco_venda_m`, `estoque_minimo`, `fornecedor_id`, `forma_uso`, `rendimento`, `minutos_por_uso`, `ativo`, `observacoes` |
| **Cadastrar ou renomear categoria do estoque**<br>`estoque_categoria_salvar` | Altera | Cria uma categoria de produtos do estoque (sem categoria_id) ou renomeia uma existente. Se já existe com o mesmo nome, devolve a existente. | `categoria_id`, `nome`*, `descricao` |
| **Ver etapas de serviço**<br>`etapas_listar` | Leitura | Lista as etapas de serviço (fichas técnicas) com insumos, a que serviço/pacote estão ligadas e o custo de cada uma. Com etapa_id, mostra uma etapa completa, com o procedimento. | `etapa_id`, `servico`, `pacote_id`, `incluir_inativas` |
| **Cadastrar ou editar etapa de serviço**<br>`etapa_salvar` | Altera | Cria uma etapa (sem etapa_id; nome obrigatório) ou altera uma existente. 'insumos', quando enviado, SUBSTITUI a lista de insumos da etapa (quantidade na forma de uso do produto: ml/un/m, usos ou minutos). 'vinculos', quando enviado, SUBSTITUI a que serviço ou pacote a etapa pertence (sem pacote_id = vale para todos os pacotes da categoria). A baixa de estoque da OS segue essas ligações. | `etapa_id`, `nome`, `descricao`, `procedimento`, `tempo_min`, `colaboradores`, `agua_litros`, `energia_kwh`, `outros_custos`, `ordem`, `ativo`, `insumos`, `vinculos` |
| **Consultar precificação**<br>`precificacao_consultar` | Leitura | Calcula, como a tela Precificação, o custo de cada pacote (insumos, mão de obra, ferramentas, água, energia, PPF, rateio dos fixos), o preço sugerido pela margem desejada e a margem real do preço atual. Também devolve os parâmetros usados. | `pacote_id`, `servico`, `preco_para_empresa`, `arredondar_para` |
| **Alterar parâmetros de custo e preço**<br>`precificacao_parametros_atualizar`<br>só administrador | Altera | Altera valor-hora, água, energia, custos fixos, impostos, taxas, comissão e margem desejada da precificação. Só o administrador. | `campos`* |

<a id="compras-ppf"></a>

## Compras, saldo e rolos de PPF

Entrada de compra com frete e imposto, fornecedores, ajuste de saldo e metros de película por rolo.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver fornecedores**<br>`fornecedores_listar` | Leitura | Lista os fornecedores do estoque com contato e CNPJ. Traz o id, usado na entrada de compra e no cadastro de rolo. | `busca`, `incluir_inativos`, `limite` |
| **Cadastrar ou editar fornecedor**<br>`fornecedor_salvar` | Altera | Cadastra um fornecedor (sem fornecedor_id; nome obrigatório) ou altera um existente. Se já há um com o mesmo nome ou CNPJ, devolve o existente. | `fornecedor_id`, `nome`, `cnpj`, `contato`, `email`, `telefone`, `observacoes`, `ativo` |
| **Registrar entrada de compra no estoque**<br>`estoque_entrada_registrar` | Cria | Dá entrada de uma compra de produto ou insumo: soma no saldo, cria o lote e atualiza o custo do produto. O sistema também lança sozinho a saída no Financeiro (produtos + frete + imposto), na data da compra. A quantidade é na unidade do produto: 2 galões de 5 L de um produto contado em ml são 10000. Película de PPF entra como rolo, não por aqui. | `produto_id`*, `quantidade`*, `valor_produtos`*, `valor_frete`, `valor_imposto`, `frete_no_custo`, `imposto_no_custo`, `fornecedor_id`, `nota_fiscal`, `lote`, `data_compra`, `data_validade`, `repetir` |
| **Ver entradas e saídas do estoque**<br>`estoque_movimentos_listar` | Leitura | Histórico de um período: compras (valor, fornecedor, nota, lote), movimentos de saldo (entrada, saída, ajuste) e movimentos dos rolos de PPF. | `produto_id`, `de`, `ate`, `limite` |
| **Ajustar saldo do estoque**<br>`estoque_ajustar` | Altera | Corrige o saldo de um produto ou insumo sem registrar compra: entrada (soma), saida (tira, sem passar do saldo) ou contagem (o saldo passa a ser a quantidade contada). Não mexe no custo nem no Financeiro. Metros de película ficam no rolo, não aqui. | `produto_id`*, `tipo`*, `quantidade`*, `motivo`*, `repetir` |
| **Ver rolos de PPF**<br>`ppf_rolos_listar` | Leitura | Lista os rolos de película com metros restantes, custo e venda por metro, lote e local, e o total de metros por produto. Sem os já finalizados, salvo se pedido. | `produto_id`, `status`, `busca`, `incluir_finalizados`, `limite` |
| **Dar entrada em rolo de PPF**<br>`ppf_rolo_cadastrar` | Cria | Cadastra um ou mais rolos iguais de uma película (produto do tipo pelicula_ppf). Os valores são por rolo. O custo por metro sai de (compra + frete + imposto) ÷ comprimento, e o custo da película é recalculado. O sistema lança sozinho a saída no Financeiro, na data da compra. | `produto_id`*, `comprimento_m`*, `valor_compra`*, `quantidade_rolos`, `valor_frete`, `valor_imposto`, `custo_por_metro`, `preco_venda_m`, `largura_m`, `fornecedor_id`, `lote`, `localizacao`, `data_compra`, `observacoes`, `repetir` |
| **Dar baixa ou ajustar rolo de PPF**<br>`ppf_rolo_movimentar` | Altera | Registra metros num rolo: consumo (aplicado num carro), retalho_gerado (sobra cortada) ou ajuste (positivo devolve, negativo tira). Não deixa o rolo ficar negativo nem passar do comprimento original. Aceita o número da OS em que a película foi aplicada. | `rolo_id`, `codigo`, `tipo`*, `metros`*, `os_numero`, `descricao`, `repetir` |

<a id="pessoal-tributario"></a>

## Pessoal e Tributário (só administrador)

Equipe, contratos, férias, ponto, escala, comissões e configuração tributária.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver equipe (Pessoal)**<br>`pessoal_listar`<br>só administrador | Leitura | Lista as pessoas da equipe com cargo, admissão, contrato vigente (tipo, valor, horas) e férias lançadas. Só o administrador. | `incluir_inativos` |
| **Cadastrar ou editar pessoa da equipe**<br>`pessoa_salvar`<br>só administrador | Altera | Cadastra uma pessoa (sem pessoa_id; nome e contrato obrigatórios) ou altera o cadastro. Não muda salário nem tipo de contrato de quem já existe (isso é um contrato novo). Só o administrador. | `pessoa_id`, `nome`, `cargo`, `executa_servico`, `data_admissao`, `data_desligamento`, `ativo`, `observacoes`, `contrato` |
| **Novo contrato (reajuste)**<br>`contrato_salvar`<br>só administrador | Altera | Lança um novo contrato para a pessoa a partir de vigencia_inicio (reajuste, troca de tipo). O contrato anterior é encerrado no dia anterior, como no painel. Só o administrador. | `pessoa_id`*, `tipo`*, `valor_base`*, `dias_mes`, `beneficios`, `horas_semana`, `fator_produtivo_pct`, `vigencia_inicio`, `observacoes` |
| **Lançar férias**<br>`ferias_lancar`<br>só administrador | Cria | Lança um período de férias (1 a 30 dias) para a pessoa, com abono opcional (até 10 dias). Só o administrador. | `pessoa_id`*, `inicio`*, `fim`*, `abono_dias`, `observacoes` |
| **Ver ponto da equipe**<br>`ponto_ver`<br>só administrador | Leitura | Resumo do ponto no mês por pessoa: dias, horas trabalhadas, previstas na escala e saldo. Com pessoa_id, traz também cada registro do mês e a escala semanal dela. Só o administrador. | `competencia`, `pessoa_id` |
| **Lançar ponto de colaborador**<br>`ponto_registrar`<br>só administrador | Cria | Lança registros de ponto de uma pessoa num dia (entrada, pausa_inicio, pausa_fim, saida), marcados como lançamento manual da gestão. Aceita o dia inteiro de uma vez e confere a sequência com o que já foi batido. Não altera registro existente nem aceita horário futuro. Só o administrador. | `pessoa_id`*, `data`*, `registros`*, `observacao` |
| **Definir escala semanal**<br>`escala_salvar`<br>só administrador | Altera | Define a escala semanal de uma pessoa. A lista enviada SUBSTITUI a escala atual: dia que não vier fica como folga. O saldo de horas do mês é calculado por ela. Só o administrador. | `pessoa_id`*, `dias`* |
| **Ver comissões do mês**<br>`comissoes_ver`<br>só administrador | Leitura | Comissão de cada pessoa no mês, calculada pelas OS entregues com executor definido, com o percentual de cada um e o que já foi fechado ou pago. Fechar e pagar comissão é no painel. Só o administrador. | `competencia` |
| **Definir percentual de comissão**<br>`comissao_percentual_salvar`<br>só administrador | Altera | Define o percentual de comissão de uma pessoa. Vale para os meses ainda não pagos. Só o administrador. | `pessoa_id`*, `percentual`*, `ativo` |
| **Ver configuração tributária**<br>`tributario_ver`<br>só administrador | Leitura | Mostra regime, alíquotas (ISS, IRPJ/CSLL, PIS/COFINS, Simples), reforma tributária (IBS/CBS por ano), split payment e encargos da folha. Só o administrador. | nenhum |
| **Alterar configuração tributária**<br>`tributario_atualizar`<br>só administrador | Altera | Altera regime e alíquotas (campos), encargos da folha (encargos) e as alíquotas de IBS/CBS de um ano (aliquota_ano). Só os campos enviados mudam. Só o administrador. | `campos`, `encargos`, `aliquota_ano` |

<a id="financeiro"></a>

## Financeiro (opcional)

Só com a opção ligada pelo administrador. Lê, registra e gera a cobrança da OS (Pix, boleto ou cartão); nunca apaga nem altera lançamento.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Resumo do financeiro (balancete e DRE)**<br>`financeiro_resumo` | Leitura | Balancete do período: entradas, saídas e saldo, totais por categoria e por forma de pagamento, contas a receber e o DRE gerencial (regime de caixa, mesma conta da aba DRE). Precisa da opção Financeiro ligada. | `de`, `ate` |
| **Ver lançamentos do financeiro**<br>`financeiro_lancamentos_listar` | Leitura | Lista os lançamentos (entradas e saídas) do período, com categoria, forma de pagamento e OS ligada. Precisa da opção Financeiro ligada. | `de`, `ate`, `tipo`, `categoria`, `busca`, `limite` |
| **Ver contas a receber**<br>`contas_receber_listar` | Leitura | Lista as OS com saldo em aberto (valor, já pago, falta pagar, cliente e WhatsApp). Precisa da opção Financeiro ligada. | `limite` |
| **Registrar pagamento de OS**<br>`os_pagamento_registrar` | Altera | Registra um pagamento (total ou parcial) numa OS, como o botão Registrar pagamento do painel: atualiza o que já foi pago e lança a entrada no Financeiro. Não passa do saldo devido. Não emite nota fiscal nem entrega a OS. Precisa da opção Financeiro ligada. | `os_id`, `numero`, `valor`*, `forma_pagamento`*, `data_pagamento`, `observacoes` |
| **Gerar cobrança da OS**<br>`os_cobranca_gerar` | Altera | Gera no Asaas da estética a cobrança do saldo da OS, por Pix, boleto ou página de pagamento com cartão, e devolve a mensagem de WhatsApp pronta. O valor é sempre o saldo da OS. Cobrança pendente do mesmo tipo é reaproveitada. Exige CPF ou CNPJ e e-mail do cliente; boleto exige também o endereço. O Asaas pode avisar o cliente por conta própria. Precisa da opção Financeiro ligada. | `os_id`, `numero`, `tipo`*, `confirmar` |
| **Conferir se a cobrança foi paga**<br>`os_cobranca_conferir` | Altera | Consulta no Asaas a última cobrança da OS. Se o cliente já pagou, registra o pagamento na OS e no Financeiro e, com a emissão de notas ligada, emite a nota da OS quitada, como no painel. Precisa da opção Financeiro ligada. | `os_id`, `numero` |
| **Registrar lançamento no financeiro**<br>`lancamento_registrar` | Cria | Cria um lançamento novo de entrada ou saída (ex.: conta de luz, guia de imposto paga como DAS ou ISS na categoria Impostos/Taxas, compra avulsa, receita de curso). Não é para pagamento de OS. Não altera nem apaga lançamentos. Precisa da opção Financeiro ligada. | `tipo`*, `descricao`*, `valor`*, `categoria`, `forma_pagamento`, `data_lancamento`, `competencia`, `observacoes` |
| **Ver despesas fixas**<br>`despesas_fixas_listar` | Leitura | Lista as despesas fixas do mês (aluguel, internet, contador) com valor, vencimento e categoria, e o total das ativas. Precisa da opção Financeiro ligada. | `incluir_inativas` |
| **Cadastrar ou editar despesa fixa**<br>`despesa_fixa_salvar` | Altera | Cadastra uma despesa fixa mensal (sem despesa_id; nome e valor) ou altera uma existente. Entra nos custos fixos da precificação. Não cria nem muda lançamento já feito. Precisa da opção Financeiro ligada. | `despesa_id`, `nome`, `valor`, `categoria`, `dia_vencimento`, `forma_pagamento`, `ativo`, `observacoes` |

<a id="nota-fiscal"></a>

## Nota fiscal (opcional)

NFS-e sempre ligada a uma OS paga, com prévia antes de emitir. Segue a opção do Financeiro.

| Ferramenta | Tipo | O que faz | Parâmetros |
| --- | --- | --- | --- |
| **Ver a nota fiscal de uma OS**<br>`nota_fiscal_ver` | Leitura | Mostra a situação da nota fiscal de uma OS (emitida, enviando, com erro, cancelada, dispensada ou sem nota), se a OS já pode ter nota e o que falta para emitir. Nota emitida traz número, PDF e a mensagem de WhatsApp para o cliente. Precisa da opção Financeiro ligada. | `os_id`, `numero` |
| **Ver notas fiscais do mês**<br>`notas_fiscais_listar` | Leitura | Notas emitidas e canceladas no mês com o total, as que pedem atenção (enviando ou com erro) e as OS pagas ainda sem nota. Precisa da opção Financeiro ligada. | `mes` |
| **Emitir a nota fiscal de uma OS**<br>`nota_fiscal_emitir` | Altera | Emite na prefeitura, pelo Asaas, a NFS-e de uma OS 100% paga, com o valor, o cliente e os serviços da própria OS. É um documento fiscal real, e o cancelamento é só pelo painel. Uma nota por OS: repetir não duplica. Nota com erro é tentada de novo. Exige CPF ou CNPJ do cliente e os Dados fiscais preenchidos. Precisa da opção Financeiro ligada. | `os_id`, `numero`, `confirmar` |
| **Atualizar a situação da nota**<br>`nota_fiscal_atualizar` | Altera | Consulta o Asaas e atualiza a situação da nota de uma OS que ficou em enviando. Não emite nem cancela. Precisa da opção Financeiro ligada. | `os_id`, `numero` |

\* parâmetro obrigatório.
