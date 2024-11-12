### Objetivo do Documento
Esta pagina tem como objetivo documentar os processos, apresentar os modelos As Is, o modelo To Be, utilizando a notação BPMN.

---

#### 1.1 Modelo de Processo As Is

![Processo as is](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/processo_as_is.png)

#### 1.2 Modelo de Processo To Be

**To Be Produto**

![Processo to be produto](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/processo_to_be_produto.png)

**To Be Pedido**
![Processo to be pedido](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/processo_to_be_pedido.png)

#### 1.2.1 Detalhamento das Tarefas do Processo

**Produto**
| Nome da Tarefa                | Identificar-se                            |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Usuário e senha                           |
| Detalhamento do passo a passo | O usuário entra no sistema e insere seus dados de login |
| Dados de Saída                | Solicitação do cadastro de produto        |

| Nome da Tarefa                | Solicitação do cadastro de produto        |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Identificação do usuário                  |
| Detalhamento do passo a passo | O usuário acessa a área de cadastro do produto |
| Dados de Saída                | Cadastrar produto                         |

| Nome da Tarefa                | Cadastrar produto                         |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Nome do produto, valor, quantidade, fornecedor |
| Detalhamento do passo a passo | O usuário insere as características do produto |
| Dados de Saída                | Gerenciar catálogo                        |

---

**Pedido**

| Nome da Tarefa                | Receber pedido                            |
| ----------------------------- | ----------------------------------------- |
|  Dados de Entrada             | Pedido gerado pelo Cliente                |
|  Detalhamento do passo a passo| Um cliente gera um pedido              |
| Dados de Saída                | Processar pagamento, executar o serviço ou separar o produto para entrega |

| Nome da Tarefa                | Separar o pedido para entrega             |
| ----------------------------- | ----------------------------------------- |
| **Dados de Entrada**          | Pedido recebido - Produto                 |
| **Detalhamento do passo a passo** | Um cliente gera um pedido referente a um produto para entrega |
| **Dados de Saída**            | Enviar pedido                             |

| Nome da Tarefa                | Enviar pedido                             |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Separar o pedido para entrega             |
| Detalhamento do passo a passo | Produtos do pedido são coletados pela transportadora |
| Dados de Saída                | Entregar pedido - Transportadora          |

| Nome da Tarefa                | Entregar pedido                           |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Enviar pedido - Usuário                   |
| Detalhamento do passo a passo | Transportadora realiza a entrega      |
| Dados de Saída                | Confirmação de entrega                    |

| Nome da Tarefa                | Confirmação de entrega                    |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada              | Entregar pedido                           |
| Detalhamento do passo a passo | Transportadora confirma a entrega     |
| Dados de Saída               | Confirmação de entrega                    |

| Nome da Tarefa                | Executar o serviço                        |
| ----------------------------- | ----------------------------------------- |
| Dados de Entrada         | Pedido recebido - Serviço                 |
| Detalhamento do passo a passo | Um cliente gera um pedido referente a um serviço |
| **Dados de Saída**            | Serviço efetuado                          |

---

#### 1.3 Diagrama de Casos de Uso

- **1.3.1 Pedido**

![](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/UCS_Pedido_Modelagem.png)

- **1.3.2 Produto**

![](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Engenharia/UCS_Produto_Modelagem.png)

---

#### 1.4 Especificação dos Casos de Uso

**Pedido**

- **Nome:** Histórico de pedido  
  **Descrição:** O usuário pode verificar pedidos realizados e recebidos por seus clientes  
  **Ator:** Usuário  
  **Pré-condição:** Ter recebido ao menos um pedido  
  **Pós-condição:** Ter informações sobre um pedido feito  
  **Fluxo Principal:** Entrar na aba pedidos e verificar um pedido feito anteriormente  
  **Fluxo Alternativo:** Entrar na aba de pedidos e não ter nenhum pedido.

- **Nome:** Pagamento  
  **Descrição:** Cliente realiza pagamento ao usuário através do método e banco de preferência  
  **Ator:** Banco e usuário  
  **Pré-condição:** Ter um pedido recebido ainda não pago  
  **Pós-condição:** Pedido pago e processado pelo banco  
  **Fluxo Principal:** Cliente realiza o pagamento do pedido  
  **Fluxo Alternativo:** Pagamento recusado

---

**Produtos**

- **Nome:** Cadastrar produto  
  **Descrição:** Usuário informa dados do produto e recebe confirmação de cadastro  
  **Ator:** Usuário  
  **Pré-condição:** Usuário autenticado no sistema  
  **Pós-condição:** Produto cadastrado corretamente  
  **Fluxo Principal:** Usuário cadastra produto e recebe confirmação  
  **Fluxo Alternativo:** Informado sobre erro nas informações fornecidas

---

#### 1.5 Especificação das Regras de Negócio

**Produto**

1. Para cadastrar um produto, o usuário deve estar autenticado e preencher todas as informações obrigatórias corretamente.
2. O usuário pode gerenciar seu catálogo com base nos produtos cadastrados.
3. O usuário pode editar produtos previamente cadastrados.

**Pedidos**

1. Para o cliente realizar um pedido, o produto deve estar disponível no catálogo e em estoque.
2. O pagamento dos pedidos deve ser validado pelo método escolhido pelo cliente. O sistema notificará o usuário para separar o produto após confirmação.
3. Para solicitar um serviço, o cliente deve verificar a disponibilidade na agenda do prestador.
4. Após a entrega, a transportadora deve confirmar no sistema a finalização do processo.

---

#### 1.6 Especificação de Requisitos Não Funcionais

- **RNF01:** Segurança - O sistema deve garantir a autenticação segura dos usuários.
- **RNF02:** Segurança - Dados sensíveis, como informações de pagamento, devem ser criptografados.
- **RNF03:** Desempenho - O tempo de resposta para consultas e transações deve ser inferior a 3 segundos.
- **RNF04:** Desempenho - O sistema deve processar até 100 pedidos simultâneos sem queda de desempenho.
- **RNF05:** Confiabilidade - Garantia de disponibilidade de 99,9%.
- **RNF06:** Interoperabilidade - O sistema deve integrar-se com APIs de sistemas de pagamento e transportadoras.
