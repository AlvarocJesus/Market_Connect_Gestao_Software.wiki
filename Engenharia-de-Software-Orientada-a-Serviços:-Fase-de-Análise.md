Esta pagina tem como objetivo fazer a identificacao das operacoes candidatas dos processos To be, dos fluxos principais e alternativos dos casos de uso, demonstrar a distribuicao das operacoes candidatas nas camadas de servico, analisar os gaps dos servicos.

#### Identicacao das Operacoes Candidatas: Processo To be

##### Processo de Produto

| Operacoes candidatas            |
| ------------------------------- |
| Obter produtos cadastrados      |
| Inserir produto                 |
| Atualiza os dados do produto    |
| Inserir os produtos no catálogo |

##### Processo de Pedido

| Operacoes candidatas       |
| -------------------------- |
| Inserir na base de dados   |
| Atualizar status do pedido |

#### Identicacao das Operacoes Candidatas: Casos de Uso

##### Caso de Uso Pagamento

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Exibir pagamento                                   |
| Processar pagamento                                |
| Notificar cliente sobre o pagamento                |

##### Caso de Uso Confirmar Entrega

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Notificar cliente sobre o pedido                   |
| Atualizar estado do pedido                         |
| Obter informações sobre entrega                    |

##### Caso de Uso Entregar pedido

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Exibir histórico de pedido                         |
| Exibir detalhes do pedido                          |

##### Caso de Uso Cadastrar produto

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Listar os produtos                                 |
| Validar os dados do produto                        |
| Inserir produto                                    |

##### Caso de Uso Gerenciar produto

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Listar os produtos                                 |
| Listar informações de um produto                   |
| Valida os dados do produto                         |
| Editar produto                                     |

##### Caso de Uso Gerenciar Catalogo

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Listar os catálogos                                |
| Exibe um catálogo                                  |
| Inserir catálogo                                   |
| Notificar usuário sobre o catálogo                 |

##### Caso de Uso Agendamento

| Operação Candidata – Fluxo Principal e Alternativo |
| -------------------------------------------------- |
| Listar agendamentos                                |
| Validar os dados do agendamento                    |
| Inserir agendamento                                |
| Notificar usuário sobre o agendamento              |

##### Operacoes Candidatas

| Operação Candidata                    |
| ------------------------------------- |
| Exibir pagamento                      |
| Processar pagamento                   |
| Notificar cliente sobre o pagamento   |
| Notificar cliente sobre o pedido      |
| Atualizar estado do pedido            |
| Obter informações sobre entrega       |
| Exibir histórico de pedido            |
| Exibir detalhes do pedido             |
| Listar os produtos                    |
| Validar os dados do produto           |
| Inserir produto                       |
| Listar os produtos                    |
| Listar informações de um produto      |
| Valida os dados do produto            |
| Editar produto                        |
| Listar os catálogos                   |
| Exibe um catálogo                     |
| Inserir catálogo                      |
| Notificar usuário sobre o catálogo    |
| Listar agendamentos                   |
| Validar os dados do agendamento       |
| Inserir agendamento                   |
| Notificar usuário sobre o agendamento |

##### Serviços Candidatos Identificados

| <<Serviços Produto>>  |
| --------------------- |
| +ListarProdutos()     |
| +InserirProduto()     |
| +ObterUmProdutoNome() |
| +EditarProduto()      |

| <<Serviços Pedido>>      |
| ------------------------ |
| +AtualizarEstadoPedido() |
| +ListarTodosPedidos()    |
| +ListarPedidoPeloNome()  |

| <<Catálogo>>                   |
| ------------------------------ |
| +Listar os catálogos()         |
| +Exibe um catálogo pelo nome() |
| +Inserir catálogo()            |

| <<Serviços Agendamento>> |
| ------------------------ |
| +Listar agendamentos()   |
| +Inserir Agendamento()   |

| <<Serviços Pagamento>> |
| ---------------------- |
| +Exibir Pagamento()    |

| <<Serviços Notificar>>                     |
| ------------------------------------------ |
| +Notificar cliente sobre o pagamento()     |
| +Notificar cliente sobre o pedido()        |
| +Notificar o usuário sobre o catálogo()    |
| +Notificar o usuário sobre o agendamento() |

| <<Validar.>>                       |
| ---------------------------------- |
| +Validar os dados do produto()     |
| +Validar os dados do agendamento() |

##### Camada de Servicos

![Camadas de Servico](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/camada_servicos.png)

##### Analise de Gaps

| Servico candidato | Operacao Candidata               | Cenario de reuso                                                |
| ----------------- | -------------------------------- | --------------------------------------------------------------- |
| Produto           | Listar produtos                  | Operação não existente                                          |
|                   | Inserir produto                  | Operação não existente                                          |
|                   | Listar informações de um produto | Operação não existente                                          |
|                   | Editar produto                   | Operação não existente                                          |
| Pedido            | Atualizar estado do pedido       | Operação não existente                                          |
|                   | Exibir Histórico do pedido       | Operação não existente                                          |
|                   | Exibir detalhes do pedido        | Operação não existente                                          |
| Catalogo          | Listar os catálogos              | Operação não existente                                          |
|                   | Exibe um catálogo                | Operação não existente                                          |
|                   | Inserir catálogo                 | Operação não existente                                          |
| Agendamento       | Listar agendamentos              | Operação não existente                                          |
|                   | Inserir Agendamento              | Operação não existente                                          |
| Pagamento         | Exibir Pagamento                 | Operação de processamento do pagamento realizada por um serviço |
