## Coletar Requisitos do Projeto
HISTÓRIAS DE USUÁRIO

| ID   | Descrição de Histórias                                                                                                                          |
|------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| H1   | Como usuário, eu quero cadastrar meus produtos, para que possa adicioná-los ao meu catálogo de produtos.                                 |
|
| H2   | Como usuário, eu quero editar meu catálogo, para classificar e exibir meus produtos.                                                    |
|
| H3   | Como usuário, eu quero gerenciar meus produtos, para poder editar suas características.                                                 |
|
| H4   | Como usuário, eu quero poder escolher os métodos de pagamento.                                                                          |
|
| H5   | Como usuário, eu quero poder personalizar módulos que agregam ao meu negócio, para que torne o meu processo mais eficiente.             |
|
| H6   | Como usuário, eu quero poder realizar a manutenção dos módulos, para que não afete os outros módulos.                                   |
|
| H7   | Como usuário, eu quero que meus clientes possam se cadastrar, para que facilite futuras compras, salvando alguns dados.                 |
|
| H8   | Como usuário, eu quero poder cadastrar meus fornecedores, para que eu possa acompanhar e gerenciar minhas compras.                      |
|
| H9   | Como usuário, eu quero poder agendar os serviços requisitados, para que eu possa gerenciar serviços em aberto.                          |
|
| H10  | Como cliente, eu quero poder agendar serviços, para que eu possa escolher uma data melhor e mais rapidamente.                                   |
| H11  | Como usuário, eu quero poder enviar meus produtos para as empresas de transporte, para que meus clientes recebam os produtos comprados. |
|
| H12  | Como usuário, eu quero que o meu cliente possa rastrear o seu pedido, para que ele possa acompanhar sua trajetória.                     |
|
| H13  | Como usuário, eu quero poder gerenciar os pedidos, para que eu tenha controle sobre os pedidos já efetivados e em abertos.              |
|
| H14  | Como cliente, eu quero poder ver minhas compras, para que eu possa ver o histórico de compras e pedidos em andamento.                           |
| H15  | Como usuário, eu quero poder gerenciar os pedidos, para que eu tenha o histórico das NF-e.                                              |
|
CRITÉRIOS DE ACEITE DAS HISTÓRIAS

| ID   | Passos da História de Usuário                                                                                                                                       |
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| H1   | Entra no sistema, entra na área de cadastro de produto, insere os dados do produto.                                                                                |
| H2   | Entra no sistema, entra na parte de edição de catálogo, altera as classificações dos produtos e salva.                                                             |
| H3   | Entra no sistema, entra na área de edição do produto, podendo editar características do produto.                                                                   |
| H4   | Na montagem do site, o cliente escolhe quais métodos de pagamento deseja aceitar em seu negócio.                                                                   |
| H5   | Na montagem do site, o cliente pode modificar os módulos para que melhor se encaixem no seu processo de negócio.                                                   |
| H6   | Quando um módulo precisar de correção, o cliente poderá realizar a correção ou solicitar uma correção do módulo.                                                   |
| H7   | Entra no sistema, acessa a área de cadastro dos clientes, insere os dados essenciais para o cadastro.                                                              |
| H8   | Entra no sistema, acessa a área de cadastro de fornecedores, visualizando o histórico de compras e os dados dos fornecedores.                                     |
| H9   | Entra no sistema, acessa a área de agendamento e pode agendar um serviço solicitado pelo cliente.                                                                  |
| H10  | Entra no site e, no momento da contratação de um serviço, o cliente pode escolher uma data disponível para agendamento.                                           |
| H11  | Após a compra do produto no site, o sistema recebe o pedido com o endereço para onde enviar o produto.                                                             |
| H12  | Entra no site, acessa a conta do usuário, vai na área de pedidos e escolhe a opção de acompanhar pedidos.                                                          |
| H13  | Entra no site, acessa a conta do usuário, entra no histórico para visualizar o histórico de produtos comprados.                                                   |
| H14  | Entra no site, no site entre em sua conta, em compras, entre no histórico de compras para ver as compras efetuadas anteriormente.
|
| H15  | Entra no site, entre em sua conta, em pedidos, entre em gerenciar pedidos, selecione “ver NF-e” do pedido respectivo.
|

REQUIISTOS NÃO FUNCIONAIS 

| ID   | Descrição          |
|------|--------------------|
| RNF1 | Segurança          |
| RNF2 | Interoperabilidade |
| RNF3 | Desempenho         |

## Definir Escopo do Projeto 
BACKLOG INICIAL DO PRODUTO

| ID   | Descrição de Histórias                                                                                                                                             | Funcionalidades                                      | Priorização |
|------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|-------------|
| H1   | Como usuário, eu quero cadastrar meus produtos, para que possa adicioná-los ao meu catálogo de produtos.                                                    | Cadastrar Produto, Gerenciamento de produto          | Muito Alto  |
| H2   | Como usuário, eu quero editar meu catálogo, para classificar e exibir meus produtos.                                                                        | Gerenciar Catálogo                                   | Muito Alto  |
| H3   | Como usuário, eu quero gerenciar meus produtos, para poder editar suas características.                                                                     | Gerenciamento de Produto                             | Muito Alto  |
| H4   | Como usuário, eu quero poder gerenciar os métodos de pagamento, para poder escolher os métodos de pagamentos.                                              | Pagamento                                            | Alto        |
| H5   | Como usuário, eu quero poder editar quais módulos agregam ao meu negócio, para que torne o meu processo mais eficiente.                                    | Serviço de Personalização                            | Baixo       |
| H6   | Como usuário, eu quero poder realizar a manutenção por módulo, para que não afete os outros módulos.                                                       | Serviço de Manutenção                                | Médio       |
| H7   | Como usuário, eu quero que meus clientes possam se cadastrar, para que facilite futuras compras, salvando alguns dados para que não precise preencher novamente. | Cadastro Usuário                                 | Alto        |
| H8   | Como usuário, eu quero poder cadastrar meus fornecedores, para que eu possa acompanhar e gerenciar minhas compras.                                         | Cadastro de Fornecedor, Buscar Fornecedor            | Alto        |
| H9   | Como usuário, eu quero poder agendar os serviços requisitados, para que eu possa gerenciar serviços em aberto.                                             | Cadastrar agendamento, Buscar agendamento, Atualizar Agendamento, Remover Agendamento | Médio       |
| H10  | Como cliente, eu quero poder agendar serviços, para que eu possa escolher uma data melhor e mais rapidamente.                                                      | Cadastrar agendamento, Buscar agendamento, Atualizar Agendamento, Remover Agendamento | Médio       |
| H11  | Como usuário, eu quero poder enviar meus produtos, para que meus clientes recebam o produto que eles compraram.                                            | Entrega, Atualizar status do pedido                  | Alto        |
| H12  | Como usuário, eu quero que o meu cliente possa rastrear o seu pedido, para que ele possa acompanhar sua trajetória.                                        | Rastreamento                                         | Baixo       |
| H13  | Como usuário, eu quero poder gerenciar os pedidos, para que eu tenha controle sobre os pedidos que já foram efetivados e os pedidos em aberto e ter o histórico das NF-e. | Buscar pedidos, Atualizar pedidos                   | Alto        |
| H14  | Como cliente, eu quero poder ver minhas compras, para que eu possa ver o histórico de compras e pedidos em andamento.                                             | Buscar pedidos                                       | Médio       |


