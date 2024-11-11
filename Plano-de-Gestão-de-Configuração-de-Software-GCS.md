## Escopo do Plano
O Plano de Gerenciamento de Configuração descreve todas as atividades do Gerenciamento 
de Controle de Configuração e Mudança que serão executadas durante o ciclo de vida do 
produto. Suas atividades envolvem identificar a configuração do software, manter sua 
integridade durante o projeto do Market Connect e controlar sistematicamente as mudanças, 
voltado aos gerentes das equipes e seus desenvolvedores. 

## Gerência de Configuração de Software
### Itens de Configuração

| Item                            | Descrição                                                                                                                                       |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| OSS                             | Spring, Angular                                                                                                                                 |
| Frameworks                     | Springboot, Angular                                                                                                                             |
| Hardware                        | OptiPlex5000                                                                                                                                     |
| Código                          | Código Fonte Orientado a Serviço                                                                                                                 |
| LPS                             | Criação do site/E-commerce sem adições de módulos.                                                                                                |
| Serviços (APIs)                 | Pagamento, Rastreamento de produtos, Agendamento serviços, Pedidos, Cadastro cliente/fornecedor e Produto.                                     |
| Backlog/Requisitos (f)nf       | Definir LPS, montar o diagrama BPMN, definir (SLAs), Definir estratégias de teste de serviço, integração de APIs, Plano de monitoramento de serviços. |
| Diagrama BPMN                   | Confeccionar e definir nosso diagrama de negócio                                                                                               |
| Serviços Candidatos             | Funcionalidades ou módulos que foram identificados como potenciais candidatos para serem implementados como serviços independentes.           |
| Contratos de serviços           | Definir os termos do contrato de serviço                                                                                                         |
| SLAs                            | Definir os termos do contrato de serviço                                                                                                         |
| Plano de monitoramento de Serviço | Definir os métodos de monitoramento do serviço                                                                                                  |
| Documento de especificação      | Documento que fornece informações sobre o software                                                                                              |

### Identificação dos itens de Configuração 
| Acrônimo | Significado                                  |
|----------|----------------------------------------------|
| ESP      | Documento de Especificação                   |
| OSS      | Bibliotecas (Open Source Software)           |
| CGS      | Gestão de configuração de software           |
| BPMN     | Business Process Modeling Notation           |
| FW       | Frameworks                                   |
| HW       | Hardware                                      |
| LPS      | Linha de Produto de Software                 |
| API      | Serviços (APIs)                              |
| BACKLOG  | Backlog/Requisitos (f)nf                     |
| SC       | Serviços candidatos                          |
| SLA      | Contratos de serviços SLAs                   |
| PMS      | Plano de monitoramento de Serviço            |

### Armazenamento dos Itens de Configuração 
As ICs serão armazenadas no github de nosso time, sendo separados por pastas categorizadas 
como exemplo uma pasta de Iniciação, Planejamento, Execução, Monitoramento e 
Encerramento. Sendo apenas acessível ao time do projeto e aos orientadores 

## Controle de Configuração e Mudança 
### Processo de Solicitações de Mudança 
O controle será mediado pelo gestor sendo feito através do github, concedendo e revogando 
acessos além de aprovar e reprovar mudanças conforme for necessário ao decorrer do projeto. 

### Controle de Versionamento 
O controle de versionamento será feito seguindo a semântica de “Vx.y”, onde o “X” mudaria 
em caso de atualizações maiores, como a mudança de módulos principais ou reformulações de 
funções importantes ao fluxo principal do projeto, e o “Y” mudaria em caso das atualizações 
menores e patches como mudanças em módulos não principais e pequenas correções que não 
interferem no fluxo principal de nosso Software
