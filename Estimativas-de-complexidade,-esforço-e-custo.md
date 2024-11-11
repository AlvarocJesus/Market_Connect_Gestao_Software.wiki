## Estimar Complexidade: Métrica Pontos por Casos de Uso – PUC

Casos de uso

![](https://github.com/AlvarocJesus/Market_Connect_Gestao_Software/blob/main/Plano%20de%20Projeto/Caso%20de%20uso.png)

| UC ID e Descrição                                  | Tipo de Interação | Regras de Negócio | Entidades | Tipos de Manipulação | Total PNAs | Coeficiente | PA | DA | PUC |
|----------------------------------------------------|:-----------------:|:-----------------:|:---------:|:--------------------:|:----------:|:-----------:|:--:|:--:|:---:|
| UC 1 - Cadastro Usuário                            |        3          |        2          |     1     |          2           |     8      |      1      |  8 | 20 |  5  |
| UC 2 - Cadastrar Fornecedor                        |        3          |        2          |     1     |          2           |     8      |      1      |  8 | 20 |  5  |
| UC 3 - Serviço de manutenção                       |        4          |        2          |     1     |          2           |     9      |      1      |  9 | 20 |  5  |
| UC 4 - Serviço de personalização                   |        4          |        2          |     1     |          2           |     9      |      1      |  9 | 20 |  5  |
| UC 5 - Cadastrar produto                           |        3          |        2          |     1     |          2           |     8      |      1      |  8 | 20 |  5  |
| UC 6 - Gerenciar catálogo                          |        4          |        3          |     2     |          3           |    12      |      1      | 12 | 20 |  7  |
| UC 7 - Gerenciamento de produtos                   |        4          |        2          |     1     |          3           |    10      |      1      | 10 | 20 |  6  |
| UC 8 - Histórico de pedidos                        |        4          |        2          |     1     |          1           |     8      |      1      |  8 | 20 |  5  |
| UC 9 - Agendamento                                |        4          |        2          |     3     |          2           |    11      |      1      | 11 | 20 |  7  |
| UC 10 - Histórico de compras                       |        4          |        2          |     2     |          1           |     9      |      1      |  9 | 20 |  5  |
| UC 11 - Pagamento                                 |        5          |        2          |     2     |          2           |    11      |      1      | 10 | 20 |  7  |
| UC 12 - Entrega                                   |        2          |        1          |     2     |          1           |     6      |      1      |  6 | 20 |  4  |
| UC 13 - Rastreamento                              |        4          |        2          |     2     |          3           |    11      |      1      | 11 | 20 |  7  |

### UC 1: Cadastro Usuário  
Tipo de interação: Interação através da interface gráfica  
Regras de Negócio: O usuário deverá se cadastrar no sistema e ter seu login registrado no banco 
de dados. Entidades: Cliente   
Tipo de manipulação: Criar um usuário   
  
### UC 2: Cadastrar Fornecedor   
Tipo de interação: Interação através da interface gráfica  
Regras de Negócio: O usuário cadastra o fornecedor no sistema e é salvo no banco de dados.  
Entidades: Cliente  
Tipo de manipulação: Criar um Fornecedor  

### UC 3: Serviço de manutenção   
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: O usuário solicita o serviço e o funcionário realiza  
Entidades: Cliente  
Tipo de manipulação: Criar uma requisição para o serviço 

### UC 4: Serviço de personalização  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: O usuário solicita o serviço e o funcionário realiza  
Entidades: Cliente  
Tipo de manipulação: Criar uma requisição para o serviço  
  
### UC 5: Cadastrar produto  
Tipo de interação: Interação através da interface gráfica  
Regras de Negócio: O usuário cadastra no sistema um ou mais produtos e é salvo no banco de 
dados.  
Entidades: Produto  
Tipo de manipulação: Criar um produto  
  
### UC 6: Gerenciar catálogo  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Classificar os produtos, adicionar e remover da aba de vendas  
Entidades: Produto e Catálogo  
Tipo de manipulação: Atualiza o catálogo de produtos  
  
### UC 7: Gerenciamento de produtos  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Ter um produto cadastrado e realizar uma alteração  
Entidades: Produto  
Tipo de manipulação: Atualiza o produto  
  
### UC 8: Histórico de pedidos  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Usuário tem que estar logado e ter feito um pedido  
Entidades: Pedido  
Tipo de manipulação: Ler os pedidos realizados  
  
### UC 9: Agendamento  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Cliente verifica a disponibilidade de agenda do usuário e realiza um 
agendamento   
Entidades: Pedido, Usuário e agenda  
Tipo de manipulação: Cria um agendamento 

### UC 10: Histórico de compras  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Usuário tem que estar logado e ter feito um pedido   
Entidades: Compra e fornecedor  
Tipo de manipulação: Ler os pedidos   
  
### UC 11: Pagamento  
Tipo de interação: Interação através da interface gráfica e o sistema da instituição financeira 
interage através da rede  
Regras de Negócio: O cliente tem que ter um pedido e as informações de pagamento devem 
estar válidas.  
Entidades: Pedidos  
Tipo de manipulação: Cria um pagamento  
  
### UC 12: Entrega  
Tipo de interação: O sistema da transportadora interage através da rede.  
Regras de Negócio: Ter um pedido com a transportadora    
Entidades: Pedido e Cliente  
Tipo de manipulação: Ler o status da entrega  
  
### UC 13: Rastreamento  
Tipo de interação: Interação através da interface gráfica e requisição de API  
Regras de Negócio: Ter um pedido e tem que estar com a transportadora  
Entidades: Pedido e Cliente  
Tipo de manipulação: Atualizar o status do pedido  
  
  
PUC total: 73  
esforço total 73 * 20 = 1460 h/puc  
  
dias trabalho  - tHoras / (tEquipe * tHorasTrabalho)  
  - 1460 / (4 * 8) - 46 dias  
  
preço p/ pessoa: 29.440  
preço p/ equipe: 29440 * 4 = 117.760  


