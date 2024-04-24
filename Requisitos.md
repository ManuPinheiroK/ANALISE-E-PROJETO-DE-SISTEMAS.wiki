## Requisitos de usuário
### Must Have:
> - US001 - Como usuário do CareMe, quero poder agendar serviços de acordo com minha disponibilidade, facilitando a organização da minha rotina.
> - US005 - Quero a capacidade de personalizar minhas preferências de assistência para cada tipo de serviço no cadastro.
> - US003 - Como cuidadora, quero acesso fácil ao histórico de serviços prestados.
> - US009 - Eu, como usuário, gostaria que o aplicativo mostrasse o custo das minhas viagens para que eu possa ter controle financeiro dos meus gastos.
> - US011 - Eu, como cuidador gostaria que o aplicativo mostrasse as necessidades de cada usuário para que eu possa lidar com cada um.
> - US012 - Eu, como usuário gostaria que o aplicativo mostrasse o motorista em tempo real para que eu possa me preparar.

## Should Have:
> - US002 - Como usuário do CareMe, quero ter suporte em vários idiomas para facilitar o uso do aplicativo por pessoas de diferentes nacionalidades e culturas.
> - US007 - Como usuário do CareMe, quero receber notificações sobre agendamentos, chegadas de cuidadores e outros eventos importantes para me manter informado em tempo real.
> - US006 - Como usuário com deficiência visual, preciso de suporte para leitores de tela no aplicativo.
> - US010 - Eu, como usuário gostaria que o aplicativo mostrasse se o carro do cuidador é apto para minha cadeira de rodas para que ele consiga guardá-la.

## Could Have:
> - US004 - Como usuário do CareMe, quero poder avaliar os cuidadores após cada serviço para garantir a qualidade dos serviços prestados e selecionar os melhores profissionais para futuros atendimentos.
> - US008 - Gostaria de um modo noturno para facilitar a leitura do aplicativo à noite.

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

| RQF - 6 | Controle Financeiro de Viagens | 
|-|-| 
| Função: | Mostrar o custo das viagens dos usuários | 
| Descrição: | Este requisito visa permitir que os usuários tenham controle financeiro sobre seus gastos de viagem, fornecendo informações sobre o custo total das viagens realizadas. | 
| Entradas: | Viagens realizadas pelos usuários | 
| Origem: | Usuários do aplicativo | 
| Saídas: | Custo total das viagens | 
| Destino: | Interface do aplicativo | 
| Ação: | O aplicativo exibirá o custo total das viagens dos usuários em uma seção dedicada ou em cada viagem individualmente, permitindo que os usuários acompanhem seus gastos. | 
| Pré-condição: | Viagens registradas no sistema | 
| Pós-condição: | Usuários têm visibilidade do custo total de suas viagens para fins de controle financeiro | 
| Efeitos colaterais: | Nenhum |

| RQF - 7 | Compatibilidade do Carro do Cuidador com a Cadeira de Rodas |
|-|-|
| Função: | Indicar se o carro do cuidador é apto para a cadeira de rodas do usuário |
| Descrição: | Este requisito visa fornecer aos usuários a informação sobre a compatibilidade do carro do cuidador com a sua cadeira de rodas, facilitando o transporte da mesma. |
| Entradas: | Informações sobre o carro do cuidador e a cadeira de rodas do usuário |
| Origem: | Usuário do aplicativo |
| Saídas: | Indicação de compatibilidade do carro com a cadeira de rodas |
| Destino: | Interface do aplicativo |
| Ação: | O aplicativo irá verificar as especificações do carro do cuidador e da cadeira de rodas do usuário para determinar se são compatíveis, exibindo essa informação de forma clara na interface. |
| Pré-condição: | Informações sobre o carro do cuidador e a cadeira de rodas do usuário registradas no sistema |
| Pós-condição: | Usuários têm visibilidade da compatibilidade entre o carro do cuidador e sua cadeira de rodas, facilitando o transporte |
| Efeitos colaterais: | Nenhum |

| RQF - 8 | Visualização das Necessidades dos Usuários |
|-|-|
| Função: | Mostrar as necessidades individuais de cada usuário |
| Descrição: | Este requisito tem como objetivo fornecer aos cuidadores acesso às necessidades específicas de cada usuário, permitindo-lhes lidar adequadamente com cada um. |
| Entradas: | Informações sobre as necessidades de cada usuário |
| Origem: | Registros individuais de cada usuário no sistema |
| Saídas: | Lista de necessidades de cada usuário |
| Destino: | Interface do aplicativo para os cuidadores |
| Ação: | O aplicativo exibirá as necessidades individuais de cada usuário de forma organizada e acessível para os cuidadores, proporcionando-lhes informações importantes para oferecer assistência adequada. |
| Pré-condição: | Informações detalhadas sobre as necessidades de cada usuário devidamente registradas no sistema |
| Pós-condição: | Cuidadores têm visibilidade das necessidades específicas de cada usuário, facilitando a prestação de cuidados personalizados |
| Efeitos colaterais: | Nenhum |

| RQF - 9 | Visualização do Motorista em Tempo Real |
|-|-|
| Função: | Mostrar a localização do motorista em tempo real |
| Descrição: | Este requisito tem como objetivo fornecer aos usuários a capacidade de visualizar a localização atual do motorista em tempo real, permitindo que se preparem para a chegada do mesmo. |
| Entradas: | Localização atual do motorista |
| Origem: | Dispositivo do motorista e do usuário |
| Saídas: | Representação visual da localização do motorista no mapa |
| Destino: | Interface do aplicativo para os usuários |
| Ação: | O aplicativo irá mostrar a localização em tempo real do motorista no mapa, permitindo que o usuário acompanhe sua aproximação e se prepare para sua chegada. |
| Pré-condição: | Motorista e usuário conectados ao aplicativo e com acesso à localização ativado |
| Pós-condição: | Usuários têm visibilidade da localização atual do motorista em tempo real |
| Efeitos colaterais: | Nenhum |

| RQF - 10 | Suporte para Leitores de Tela |
|-|-|
| Função: | Fornecer suporte para leitores de tela no aplicativo |
| Descrição: | Este requisito tem como objetivo garantir que o aplicativo seja acessível para usuários com deficiência visual, fornecendo suporte completo para leitores de tela. |
| Entradas: | Interactions do usuário no aplicativo |
| Origem: | Dispositivo do usuário |
| Saídas: | Áudio ou representações em Braille das informações exibidas na tela |
| Destino: | Leitores de tela utilizados pelos usuários |
| Ação: | O aplicativo será desenvolvido de forma a fornecer informações adequadas para leitores de tela, permitindo que usuários com deficiência visual interajam com todas as funcionalidades do aplicativo de maneira eficaz. |
| Pré-condição: | Desenvolvimento do aplicativo com considerações de acessibilidade para leitores de tela |
| Pós-condição: | Usuários com deficiência visual podem utilizar o aplicativo com leitores de tela de forma eficiente |
| Efeitos colaterais: | Nenhum |

| RQF - 11 | Notificações em Tempo Real |
|-|-|
| Função: | Receber notificações sobre agendamentos, chegadas de cuidadores e outros eventos importantes |
| Descrição: | Este requisito visa proporcionar aos usuários do CareMe a capacidade de receber notificações em tempo real sobre agendamentos de cuidadores, chegadas dos mesmos e outros eventos relevantes, mantendo-os informados sobre o andamento dos serviços. |
| Entradas: | Agendamentos, chegadas de cuidadores, e outros eventos importantes |
| Origem: | Sistema de agendamento e monitoramento do CareMe |
| Saídas: | Notificações push ou mensagens no aplicativo |
| Destino: | Dispositivo móvel dos usuários |
| Ação: | O sistema enviará notificações em tempo real para os usuários do CareMe sobre agendamentos confirmados, chegadas de cuidadores e outros eventos importantes, garantindo que estejam sempre informados sobre o status de seus serviços. |
| Pré-condição: | Agendamentos e eventos importantes registrados no sistema |
| Pós-condição: | Usuários recebem notificações em tempo real para se manterem informados sobre seus serviços |
| Efeitos colaterais: | Nenhum |

| RQF - 12 | Modo Noturno |
|-|-|
| Função: | Implementar um modo noturno no aplicativo |
| Descrição: | Este requisito tem como objetivo oferecer aos usuários a opção de utilizar um modo noturno no aplicativo, facilitando a leitura durante a noite e reduzindo o cansaço visual. |
| Entradas: | Ativação do modo noturno |
| Origem: | Usuário do aplicativo |
| Saídas: | Interface do aplicativo com cores adaptadas ao modo noturno |
| Destino: | Dispositivo do usuário |
| Ação: | O aplicativo permitirá que os usuários ativem o modo noturno, alterando a paleta de cores da interface para tons mais escuros, reduzindo o brilho e melhorando a legibilidade durante a noite. |
| Pré-condição: | Opção de modo noturno disponível no aplicativo |
| Pós-condição: | Usuários podem alternar entre o modo noturno e o modo padrão conforme sua preferência de iluminação |
| Efeitos colaterais: | Nenhum |

### Requisitos não-funcionais:
> - RQNF001 - O aplicativo deve pesar menos que 1GB. [Tamanho]
> - RQNF002 - O aplicativo deve encontrar motorista em menos de 10 minutos. [Velocidade]
> - RQNF003 - Os motoristas e cuidadores do aplicativo devem ter o CNH verificado. [Confiabilidade]
> - RQNF004 - Os clientes tem que ter a identidade confirmada no aplicativo. [Confiabilidade]
> - RQNF005 - O aplicativo deve estar disponível para download em todas as plataformas. [Download]
> - RQNF006 - O aplicativo deve ser guardada com a maior segurança possível. [Segurança]
> - RQNF007 - Deve ser projetado para suportar futuras atualizações de hardware e software. [Portabilidade]
> - RQNF008 -  O sistema deve ser intuitivo e fácil de usar para os usuários idosos e pessoas com deficiência, com interface adaptável. [Usabilidade e Acessibilidade]

## Matriz de Rastreabilidade
| | US001 | US002 | US003 | US004 | US005 | US006 | US007 | US008 | US009 | US010 | US011 | US012 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01 | | | |x| | | | | | | | | |
| RQF-02 |x| | | | | | | | | | | | |
| RQF-03 | |x| | | | | | | | | | | |
| RQF-04 | | |x| | | | | | | | | | |
| RQF-05 | | | | |x| | | | | | | | |
| RQF-06 | | | | | | | | |x| | | | |
| RQF-07 | | | | | | | | | |x| | | |
| RQF-08 | | | | | | | | | | |x| | |
| RQF-09 | | | | | | | | | | | |X| |
| RQF-10 | | | | | |X| | | | | | | |
| RQF-11 | | | | | | |X| | | | | | |
| RQF-12 | | | | | | | |X| | | | | |
| RQNF-01 | | | | | | | | | | | | |
| RQNF-02 | | | | | | | | | | | | |
| RQNF-03 | | | | | | | | | | | | |
| RQNF-04 | | | | | | | | | | | | |
| RQNF-05 | | | | | | | | | | | | |
| RQNF-06 | | | | | | | | | | | | |
| RQNF-07 | | | | | | | | | | | | |
| RQNF-08 | | | | | | | | | | | | |
