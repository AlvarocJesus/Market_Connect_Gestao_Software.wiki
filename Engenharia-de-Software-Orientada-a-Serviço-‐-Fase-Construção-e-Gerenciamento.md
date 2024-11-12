Esta pagina tem como objetivo mostrar a elaboracao de 3 estrategias de testes, as metricas elaboradas, os incidentes, os alertas e as possiveis acoes corretivas

## Estrategias de testes

listar os requisitos que serão testados, recomendando e descrevendo as
estratégias a serem empregadas nesses testes

### Teste de Integracao

|                         |                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| Objetivo do Teste:      | Testar a capacidade de comunicação com o banco de dados                                     |
| Técnica:                | Enviar 100 requisições utilizando o serviço de produto                                      |
| Critério de Finalização | A comunicação é considerada bem-sucedida quando consegue se buscar os 100 produtos enviados |

### Teste de Performance

|                         |                                                        |
| ----------------------- | ------------------------------------------------------ |
| Objetivo do Teste:      | Avaliar o desempenho do serviço produto                |
| Técnica:                | Enviar 451 requisições por segundo, durante uma hora   |
| Critério de Finalização | Se o tempo de resposta do serviço manteve a média de 5 |
| segundos                |

### Teste End to End

|                         |                                                                                                                                                                                                                                               |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Objetivo do Teste:      | Validar o funcionamento completo do serviço produto                                                                                                                                                                                           |
| Técnica:                | O Usuário irá se logar, irá acessar a área de produto, clicará no botão cadastrar produto, irá preencher os campos com os dados do produto, irá clicar no botão salvar produto, irá buscar todos os produtos cadastrados ou algum específico. |
| Critério de Finalização | O teste é finalizado quando todos os fluxos de uso do serviço produto, forem realizados com sucesso e sem erros                                                                                                                               |

## Manutencao de Servicos

Tem por objetivo manter os serviços em operação e assegurar que as políticas e SLAs definidas estejam sendo respeitadas, conforme as seguintes métricas, alertas e incidentes:

Serviço: Produto <br>
Operação: Obter todos os Produtos

### Metricas

Métrica 1: Medir o tempo médio de resposta do serviço produto <br>
Métrica 2: Verificar se os privilégios do usuário logado são os necessários para a exibição dos produtos <br>
Métrica 3: Verificar a infraestrutura do serviço de produto <br>
Métrica 4: Verificar a integração com o banco de dados <br>

### Alertas: (descrever alertas para as métricas identificadas acima)

Alerta 1: Enviar uma mensagem de alerta para o suporte caso o tempo médio de resposta do serviço produto seja superior a 5 segundos <br>
Alerta 2: Notifica o usuário que será bloqueado o acesso caso este erre o login pela 4ª vez <br>
Alerta 3: Enviar uma mensagem para a equipe de infraestrutura, quando o uso dos recursos estiver acima de 65% <br>
Alerta 4: Enviar uma mensagem de alerta para o suporte caso o tempo médio de resposta do serviço produto seja superior a 5 segundos <br>

### Incidentes:

anterior
Incidente 1: Um congestionamento na comunicação com o banco de dados <br>
Incidente 2: O usuário é bloqueado após as 4 tentativas <br>
Incidente 3: Uso dos recursos de infraestrutura igual ou acima de 90% <br>
Incidente 4: A consulta retorna sem nenhuma informação <br>

### Ações Corretivas

Ação Corretiva 1: Tentativa de reinicialização do serviço produto <br>
Ação Corretiva 2: O usuário entra em contato com a esquipe de suporte <br>
Ação Corretiva 3: Alocação de mais recursos de infraestrutura <br>
Ação Corretiva 4: Utilizar o Backup <br>

## Monitoração de Atividades de Negócio

Tem por objetivo monitorar o desempenho dos processos de negócio, avaliando as seguintes métricas

Métrica de Negócio 1: Análise de tempo de ciclo <br>
Métrica de Negócio 2: Taxa de Conformidade com SLA <br>
Métrica de Negócio 3: Taxa de Erros e Re-trabalho <br>
Métrica de Negócio 4: Taxa de Conclusão de Processos