## Requisitos de usuário
### Must Have:
> - US001 - Como usuário do CareMe, quero poder agendar serviços de acordo com minha disponibilidade, facilitando a organização da minha rotina.

## Should Have:
> - US002 - Como usuário do CareMe, quero ter suporte em vários idiomas para facilitar o uso do aplicativo por pessoas de diferentes nacionalidades e culturas.
> - US003 - Como usuário do CareMe, quero receber notificações sobre agendamentos, chegadas de cuidadores e outros eventos importantes para me manter informado em tempo real.

## Could Have:
> - US004 - Como usuário do CareMe, quero poder avaliar os cuidadores após cada serviço para garantir a qualidade dos serviços prestados e selecionar os melhores profissionais para futuros atendimentos.

## Would Have:
> -

## Requisitos de Sistema
### Requisitos Funcionais
| RQF - 1 | Avaliação | 
|-|-| 
| Função: | Avaliar cuidadores após cada serviço. | 
| Descrição: | Permitir aos usuários do CareMe avaliar os cuidadores após cada serviço para garantir a qualidade dos serviços prestados e selecionar os melhores profissionais para futuros atendimentos.  | 
| Entradas: | Avaliação do cuidador. |
| Origem: | Aplicativo CareMe. |
| Saídas: | Avaliação do cuidador. |
| Destino: | Banco de dados do CareMe. |
| Ação: | Após cada serviço, o usuário do CareMe pode avaliar o cuidador, garantindo a qualidade do serviço e selecionando profissionais qualificados para futuros atendimentos. |
| Pré-condição: | Usuário deve estar logado no aplicativo CareMe. |
| Pós-condição: |Avaliação registrada no banco de dados do CareMe. |
| Efeitos colaterais: | Nenhum. |

| RQF - 2 | Agendamento | 
|-|-| 
| Função: | Agendar serviços de acordo com a disponibilidade do usuário. | 
| Descrição: | Permitir aos usuários do CareMe agendar serviços de acordo com sua disponibilidade, facilitando a organização da rotina.  | 
| Entradas: | Data e hora desejadas para o serviço. |
| Origem: | Aplicativo CareMe. |
| Saídas: | Confirmação do agendamento. |
| Destino: | Banco de dados do CareMe. |
| Ação: | Usuário seleciona a data e hora desejadas para o serviço no aplicativo CareMe, e o agendamento é confirmado e registrado no banco de dados. |
| Pré-condição: | Usuário deve estar logado no aplicativo CareMe. |
| Pós-condição: | Agendamento confirmado e registrado no banco de dados do CareMe. |
| Efeitos colaterais: | Nenhum. |

| RQF - 3 | Idiomas | 
|-|-| 
| Função: | Suporte em vários idiomas. | 
| Descrição: | Oferecer suporte em diferentes idiomas no aplicativo CareMe para facilitar o uso por pessoas de diferentes nacionalidades e culturas.  | 
| Entradas: | Seleção de idioma preferido pelo usuário. |
| Origem: | Aplicativo CareMe. |
| Saídas: | Interface do aplicativo no idioma selecionado pelo usuário. |
| Destino: | Banco de dados do CareMe. |
| Ação: | Usuário seleciona o idioma desejado na configuração do aplicativo, e a interface do aplicativo é exibida no idioma escolhido. |
| Pré-condição: | O usuário deve solicitar suporte em um idioma específico. |
| Pós-condição: | Interface do aplicativo exibida no idioma selecionado pelo usuário. |
| Efeitos colaterais: | Nenhum. |

| RQF - 4 | Notificações | 
|-|-| 
| Função: | Receber notificações personalizadas sobre eventos importantes. | 
| Descrição: | Permitir que o usuário do CareMe receba notificações sobre agendamentos, chegadas de cuidadores e outros eventos relevantes para se manter informado em tempo real. | 
| Entradas: | Eventos relevantes (agendamentos, chegadas de cuidadores, etc.). |
| Origem: | Aplicativo CareMe. |
| Saídas: | Notificações personalizadas exibidas no dispositivo do usuário. |
| Destino: | Dispositivo móvel do usuário. |
| Ação: | O sistema do CareMe envia notificações personalizadas para o dispositivo do usuário com base nos eventos relevantes. |
| Pré-condição: | O usuário deve ter eventos agendados ou outros eventos relevantes. |
| Pós-condição: | O usuário recebe notificações personalizadas sobre os eventos importantes. |
| Efeitos colaterais: | Nenhum. |

### Requisitos não-funcionais:
> - RQNF001 - O aplicativo deve pesar menos que 1GB. [Tamanho]
> - RQNF002 - O aplicativo deve encontrar motorista em menos de 10 minutos. [Velocidade]
> - RQNF003 - Os motoristas e cuidadores do aplicativo devem ter o CNH verificado. [Confiabilidade]
> - RQNF004 - Os clientes tem que ter a identidade confirmada no aplicativo. [Confiabilidade]

## Matriz de Rastreabilidade
| | US001 | US002 | US003 | US003 |
|-|-|-|-|-|
| RQF-01 | | | |x|
| RQF-02 |x| | | |
| RQF-03 | |x| | |
| RQF-04 | | |x| |
| RQNF-01 | | | | |
| RQNF-02 | | | | |
| RQNF-03 | | | | |
| RQNF-04 | | | | |