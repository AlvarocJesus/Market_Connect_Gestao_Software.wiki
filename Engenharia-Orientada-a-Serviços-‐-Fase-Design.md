Esta pagina tem como mostrar os esquemas de mensagem, interfaces, as políticas e SLA's e os diagramas de realização dos serviços

## Esquemas de Mensagens dos Serviços

| <<Mensagem.>> <br> Dados produto |
| -------------------------------- |
| nome: String                     |
| Descrição: String                |
| valor: double                    |
| quantidade: int                  |
| imagem: String                   |

| <<Mensagem.>> <br> Dados pedido |
| ------------------------------- |
| numero: int                     |
| valor pedido: double            |
| produtos: Dados produto         |
| cliente: string                 |

| <<Mensagem.>> <br> Dados catálogo |
| --------------------------------- |
| nome: String                      |
| produtos: Dados produto           |

| <<Mensagem.>> <br> Dados Agendamento |
| ------------------------------------ |
| numero: int                          |
| data: String                         |
| pedidos: Dados pedido                |

| <<Mensagem.>> <br> Dados Pagamento |
| ---------------------------------- |
| metodoPagamento: String            |
| preço: double                      |
| pedidos: Dados pedido              |

| <<Mensagem.>> <br> Dados notificar |
| ---------------------------------- |
| mensagem: String                   |
| metodoNotificacao: String          |

| <<Mensagem.>> <br> Dados Validacao |
| ---------------------------------- |
| metodoPagamento: String            |
| preço: double                      |
| pedidos: Dados pedido              |

#### Especificar Interfaces dos Serviços

| <<Interface Serviço>> <br> Produto                                                    |
| ------------------------------------------------------------------------------------- |
| + Obter todos os produtos <br> Output: Produto: Dados produto                         |
| +Obter produto pelo nome <br> Input: nome: String <br> Output: produto: Dados produto |
| +Inserir produto <br> Input: produto: Dados produto                                   |

| <<Interface Serviço>> <br> Pedido                                                   |
| ----------------------------------------------------------------------------------- |
| + Atualizar estado do pedido <br> Input: Pedido: Dados pedido                       |
| +Listar todos pedidos <br> Output: Pedido: Dados pedido                             |
| +Listar pedido pelo nome <br> Input: nome: String <br> Output: Pedido: Dados pedido |

| <<Interface Serviço>> <br> Catálogo                                                          |
| -------------------------------------------------------------------------------------------- |
| + Listar os catálogos <br> Output: catálogo: Dados do catálogo                               |
| +Exibir um catálogo pelo nome <br> Input: nome: String <br> Output: catálogo: Dados catálogo |
| +Inserir catálogo <br> Input: catálogo: Dados catálogo                                       |

| <<Interface Serviço>> <br> Agendamento                              |
| ------------------------------------------------------------------- |
| + Listar agendamentos <br> Output: agendamentos: Dados agendamentos |
| +Inserir agendamento <br> Input: agendamentos: Dados agendamentos   |

| <<Interface Serviço>> <br> Pagamento                         |
| ------------------------------------------------------------ |
| + Exibir pagamentos <br> Output: pagamentos: Dados Pagamento |

| <<Interface Serviço>> <br> Notificar                                              |
| --------------------------------------------------------------------------------- |
| + Notificar cliente sobre o pagamento() <br> Input: Notificar: Dados notificar    |
| +Notificar cliente sobre o pedido() <br> Input: Notificar: Dados notificar        |
| +Notificar o usuário sobre o catálogo() <br> Input: Notificar: Dados notificar    |
| +Notificar o usuário sobre o agendamento() <br> Input: Notificar: Dados notificar |

| <<Interface Serviço>> <br> Validar                                                                |
| ------------------------------------------------------------------------------------------------- |
| + Validar os dados do produto() <br> Input: produto: Dados produto <br> Output: validado: boolean |
| +Validar os dados do agendamento() <br> Input: agenda: Agendamento <br> Output: validado: boolean |

#### Especificar Políticas e SLA’s das Operações dos Serviços

##### Serviço Produto:

1. Segurança: autorização e autenticação
2. Performance: O tempo médio para obter a lista de produto será de 5 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

##### Serviço Pedido:

1. Segurança: autenticação
2. Performance: O tempo médio para obter a lista de pedidos será de 5 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

##### Serviço Catálogo:

1. Segurança: autorização e autenticação
2. Performance: O tempo médio para obter a listagem do catálogo será de 2 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

##### Serviço Agendamento:

1. Segurança: autenticação
2. Performance: O tempo médio para obter a listagem de agendamentos será de 15 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

##### Serviço Pagamento:

1. Segurança: autenticação
2. Confiabilidade: realizando verificação e validações das informações
3. Escalabilidade: Alocar mais recursos computacionais para este serviço
4. Registro de Auditorias: Registro do processo dos pagamentos em Logs
5. Interoperabilidade: O serviço de pagamento será trabalhado com padrões abertos de comunicação

##### Serviço Notificar:

1. Segurança: Autenticação do destinatário
2. Performance: O tempo médio de envio das notificações será de 2 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

##### Serviço Validar:

1. Registro de Auditorias: Registro do processo de validação em Logs
2. Performance: O tempo médio para realizar a validação será de 2 segundos
3. Confiabilidade: realizando verificação e validações das informações
4. Escalabilidade: Alocar mais recursos computacionais para este serviço
5. Disponibilidade: 24/7

#### Diagrama de Realização de Serviços

![Servico Agendamento](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Agendamento.png)
![Servico Catalogo](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Catalogo.png)
![Servico Notificar](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Notificar.jpg)
![Servico Pagamento](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Pagamento.png)
![Servico Pedido](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Pedido.png)
![Servico Validar](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/Fitures-Validar.jpg)