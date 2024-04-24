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

## Requisitos de usuário 2
### Must Have:
> - US001 - "Quero a capacidade de personalizar minhas preferências de assistência para cada tipo de serviço no cadastro."
> - US002 - "Como cuidadora, quero acesso fácil ao histórico de serviços prestados."

## Should Have:
> - US003 - "Como usuário com deficiência visual, preciso de suporte para leitores de tela no aplicativo."

## Could Have:
> - US004 - "Gostaria de um modo noturno para facilitar a leitura do aplicativo à noite."

## Would Have:
> -

## Requisitos de Sistema
### Requisitos Funcionais
| RQF - 5 | Cadastrar o usuário. | 
|-|-| 
| Função: | Cadastro de usuário. | 
| Descrição: | Permitir que os usuários se cadastrem na plataforma de acordo com a preferencia para cada tipo de serviço.  | 
| Entradas: | Dados do usuário (nome, idade, preferencia para cada tipo de serviço, endereço, etc.). |
| Origem: | Usuário. |
| Saídas: | Mensagem de confirmação. |
| Destino: | Banco de dados de Usuários do CareMe. |
| Ação: | Armazenar informações do usuário. |
| Requer: | Dados pessoais do usuário. |
| Pré-condição: | Nenhuma. |
| Pós-condição: | Usuário cadastrado com sucesso no CareMe. |
| Efeitos colaterais: | Potencial risco de vazamento de dados pessoais. |

### Requisitos não-funcionais:
> - RQNF001 - O aplicativo deve estar disponível para download em todas as plataformas. [Download]
> - RQNF002 - O aplicativo deve ser guardada com a maior segurança possível. [Segurança]
> - RQNF003 - Deve ser projetado para suportar futuras atualizações de hardware e software. [Portabilidade]
> - RQNF004 -  O sistema deve ser intuitivo e fácil de usar para os usuários idosos e pessoas com deficiência, com interface adaptável. [Usabilidade e Acessibilidade]

## Matriz de Rastreabilidade
| | US001 | US002 | US003 | US003 |
|-|-|-|-|-|
| RQF-05  |x| | | |
| RQNF-01 | | | | |
| RQNF-02 | | | | |
| RQNF-03 | | | | |
| RQNF-04 | | | | |