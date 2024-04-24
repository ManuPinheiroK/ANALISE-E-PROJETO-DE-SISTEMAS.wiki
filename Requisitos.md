## Requisitos de usuário
### Must Have:
> - US001 - Como usuário do CareMe, quero poder agendar serviços de acordo com minha disponibilidade, facilitando a organização da minha rotina.
> - US005 - Quero a capacidade de personalizar minhas preferências de assistência para cada tipo de serviço no cadastro.
> - US003 - Como cuidadora, quero acesso fácil ao histórico de serviços prestados.
> - US009 - Eu, como usuário, gostaria que o aplicativo mostrasse o custo das minhas viagens para que eu possa ter controle financeiro dos meus gastos.
> - US011 - Eu, como cuidador gostaria que o aplicativo mostrasse as necessidades de cada usuário para que eu possa lidar com cada um.
> - US012 - Eu, como usuário gostaria que o aplicativo mostrasse o motorista em tempo real para que eu possa me preparar.
> - US013 - Eu como usuário do aplicativo CareMe, gostaria que fosse implementado um acompanhamento em tempo real para poder ficar mais tranquilo e seguro com a viagem.
> - US014 - Eu como usuário do aplicativo CareMe, gostaria de ter uma comunicação mais próxima do cuidador, para me sentir mais seguro e ter uma interação mais privada.
> - US017 - Como usuário do CareMe, gostaria de mais opções disponíveis para atender minhas necessidades específicas, permitindo-me aproveitar o aplicativo ao máximo

## Should Have:
> - US002 - Como usuário do CareMe, quero ter suporte em vários idiomas para facilitar o uso do aplicativo por pessoas de diferentes nacionalidades e culturas.
> - US007 - Como usuário do CareMe, quero receber notificações sobre agendamentos, chegadas de cuidadores e outros eventos importantes para me manter informado em tempo real.
> - US006 - Como usuário com deficiência visual, preciso de suporte para leitores de tela no aplicativo.
> - US010 - Eu, como usuário gostaria que o aplicativo mostrasse se o carro do cuidador é apto para minha cadeira de rodas para que ele consiga guardá-la.
> - US015 - Eu como usuário do aplicativo CareMe, quero uma personalização de preferencias onde eu possa deixar salvo meus locais já visitados e/ou que eu vou com frequência, para deixar mais rápido e pratico de pedir um serviço.
> - US020 - Como usuário do CareMe  Seria ótimo se o CareMe estabelecesse parcerias para oferecer descontos exclusivos, incentivando o uso frequente do serviço.

## Could Have:
> - US004 - Como usuário do CareMe, quero poder avaliar os cuidadores após cada serviço para garantir a qualidade dos serviços prestados e selecionar os melhores profissionais para futuros atendimentos.
> - US008 - Gostaria de um modo noturno para facilitar a leitura do aplicativo à noite.
> - US016 - Eu como usuário do aplicativo CareMe, gostaria de um botão de emergência que conectasse com serviços de apoio, para casos de emergências medicas ou situações de segurança.
> - US018 - Como usuário do CareMe Seria incrível ter um recurso de rastreamento de saúde no CareMe para monitorar minha condição física e medicamentos.
> - US019 - Como usuário do CareMe Gostaria de uma comunidade online no CareMe para interagir com outros usuários e compartilhar experiências."
> - US022 - Eu como usuário do aplicativo CareMe, quero um recurso de geolocalizaçao em tempo real, para que eu possa acompanhar o cuidador chegando ao meu local.
> - US023 - Eu, como usuário do CareMe, gostaria de uma funcionalidade de lembrete de medicamentos integrada ao aplicativo, onde eu possa configurar lembretes para tomar meus medicamentos nos horários corretos, ajudando a manter minha saúde em dia.

## Would Have:
> - US021 - Eu como usuário do aplicativo CareMe, gostaria de um sistema de promoções e/ou descontos especiais para clientes frequentes, para incentivar o uso continuo do aplicativo.
> - US024 - Como usuário do CareMe, gostaria de uma opção de consulta virtual com profissionais de saúde, como médicos ou enfermeiros, para receber orientações e diagnósticos sem sair de casa, facilitando o acesso aos cuidados de saúde.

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

| RQF - 13 | Acompanhamento em tempo real | 
|-|-| 
| Função: | poder acompanhar a viagem tempo real | 
| Descrição: | permitir que o usuário do aplicativo CareMe possa acompanhar a sua viagem/serviço ou da pessoa que esta usufruindo da viagem/serviço em tempo real   | 
| Entradas: | acompanhamento da viagem/serviço em tempo real |
| Origem: | Aplicativo CareMe. |
| Saídas: | acompanhamento da viagem/serviço em tempo real |
| Destino: | Banco de dados do CareMe. |
| Ação: | usuários do CareMe podem acompanhar em tempo real a viagem/serviço de quem esta usufruindo deles seja o próprio usuário do aplicativo ou outra pessoa para quem ele pediu |
| Pré-condição: | Usuário deve estar logado no aplicativo CareMe. |
| Pós-condição: |acompanhamento em tempo real realizado pelo usuário |
| Efeitos colaterais: | Nenhum. |

| RQF - 14 | Comunicação | 
|-|-| 
| Função: |Comunicação mais próxima do cuidador com o usuário | 
| Descrição: | Permitir conversas entre usuários e prestadores de serviços para que os usuários se sintam mais seguros e tenham conversas mais privados com seus cuidadores | 
| Entradas: | Uma nova ferramenta dentro do aplicativo que disponibilize uma caixa de mensagens  |
| Origem: | Aplicativo CareMe. |
| Saídas: | caixa de mensagens entre usuários e cuidadores |
| Destino: | Banco de dados do CareMe. |
| Ação: | Usuário pede o serviço e poderá conversa através de uma caixa de mensagens com o cuidador que se disponibilizou para ele |
| Pré-condição: | Usuário deve pedir um serviço/viagem no aplicativo CareMe. |
| Pós-condição: | Conversa entre cuidador e usuário |
| Efeitos colaterais: | Nenhum. |

| RQF - 15 | Personalização de preferencias | 
|-|-| 
| Função: | Personalização de preferencia de lugares | 
| Descrição: | Permitir que o usuário possa salvar ou personalizar seu lugares preferidos ou visitados com frequência  | 
| Entradas: | Seleção de lugares visitados ou favoritos do usuário  |
| Origem: | Aplicativo CareMe. |
| Saídas: | interface de seleção de lugares personalizada |
| Destino: | Banco de dados do CareMe. |
| Ação: | Poder deixar salvo ou personalizar lugares já visitados ou visitados com frequência |
| Pré-condição: | O usuário deve usar a aba de pedir viagem/serviço . |
| Pós-condição: | interface da aba de viagens/serviços referente a lugares personalizada de acordo com a preferencia do usuário |
| Efeitos colaterais: | Nenhum. |

| RQF - 16 | Emergência | 
|-|-| 
| Função: | Botão de emergência medica ou de segurança | 
| Descrição: | Permitir que o usuário do CareMe em caso de emergência possam solicitar ajuda medica ou de segurança com um botão integrado ao serviços de apoio | 
| Entradas: | Situações de emergência |
| Origem: | Aplicativo CareMe. |
| Saídas: | Notificação para serviços de apoio sobre a situação do usuário do aplicativo CareMe e notificação no celular do usuário dizendo que o apoio já foi acionado |
| Destino: | Sedes de apoio |
| Ação: | O sistema do aplicativo CareMe aciona os serviços de apoio baseado na necessidade e nível de emergência do usuário do aplicativo CareMe |
| Pré-condição: | O usuário deve ter uma situação de emergência |
| Pós-condição: | O aplicativo aciona os serviços de apoio e notifica o usuário |
| Efeitos colaterais: | Nenhum. |

| RQF - 17 | Mais Opções para Atender Necessidades Específicas |
|-|-|
| Função: | Adicionar mais opções no aplicativo para atender às necessidades específicas dos usuários |
| Descrição: | Este requisito visa ampliar as opções disponíveis no aplicativo CareMe para permitir que os usuários possam personalizar e adaptar melhor o uso do aplicativo de acordo com suas necessidades individuais, aumentando assim a sua utilidade e aproveitamento máximo. |
| Entradas: | Preferências e necessidades específicas dos usuários |
| Origem: | Usuário do aplicativo CareMe |
| Saídas: | Novas funcionalidades e opções disponíveis no aplicativo |
| Destino: | Interface do aplicativo CareMe |
| Ação: | O aplicativo será atualizado para incluir mais opções e funcionalidades que atendam às necessidades específicas dos usuários, proporcionando uma experiência mais personalizada e adaptada às suas preferências. |
| Pré-condição: | Identificação das necessidades e preferências dos usuários |
| Pós-condição: | Usuários têm acesso a um conjunto expandido de opções para personalizar o uso do aplicativo de acordo com suas necessidades específicas |
| Efeitos colaterais: | Nenhum |

| RQF - 18 | Recurso de Rastreamento de Saúde |
|-|-|
| Função: | Implementar um recurso de rastreamento de saúde no CareMe |
| Descrição: | Este requisito tem como objetivo fornecer aos usuários do CareMe a capacidade de monitorar sua condição física e medicamentos por meio de um recurso de rastreamento de saúde integrado ao aplicativo. |
| Entradas: | Dados de saúde do usuário, informações sobre medicamentos |
| Origem: | Usuário do aplicativo CareMe |
| Saídas: | Visualização de dados de saúde e medicamentos |
| Destino: | Interface do aplicativo CareMe |
| Ação: | O aplicativo permitirá que os usuários registrem e acompanhem sua condição física, bem como o uso de medicamentos, através de um recurso de rastreamento de saúde que incluirá gráficos, alertas e outras funcionalidades para auxiliar no monitoramento. |
| Pré-condição: | Desenvolvimento e integração do recurso de rastreamento de saúde no aplicativo |
| Pós-condição: | Usuários têm acesso a um recurso completo de rastreamento de saúde para monitorar sua condição física e medicamentos |
| Efeitos colaterais: | Nenhum |

| RQF - 19 | Comunidade Online no CareMe |
|-|-|
| Função: | Implementar uma comunidade online dentro do CareMe |
| Descrição: | Este requisito tem como objetivo oferecer aos usuários do CareMe a oportunidade de interagir com outros usuários, compartilhar experiências, trocar informações e oferecer suporte mútuo por meio de uma plataforma de comunidade online integrada ao aplicativo. |
| Entradas: | Interações dos usuários na comunidade online |
| Origem: | Usuários do aplicativo CareMe |
| Saídas: | Conteúdo gerado pelos usuários, interações na comunidade |
| Destino: | Interface do aplicativo CareMe |
| Ação: | O aplicativo disponibilizará uma plataforma de comunidade online onde os usuários poderão participar de discussões, postar perguntas, compartilhar experiências, fornecer dicas e oferecer apoio uns aos outros. |
| Pré-condição: | Desenvolvimento e integração da comunidade online no aplicativo |
| Pós-condição: | Usuários têm acesso a uma comunidade online ativa e colaborativa dentro do CareMe |
| Efeitos colaterais: | Nenhum |

| RQF - 20 | Parcerias para Descontos Exclusivos |
|-|-|
| Função: | Estabelecer parcerias para oferecer descontos exclusivos aos usuários do CareMe |
| Descrição: | Este requisito tem como objetivo aumentar o valor percebido do serviço CareMe, incentivando os usuários a utilizar o aplicativo de forma mais frequente, por meio da oferta de descontos exclusivos em produtos e serviços por meio de parcerias estabelecidas com outras empresas. |
| Entradas: | Ofertas de parcerias, preferências dos usuários |
| Origem: | Equipe de parcerias do CareMe, empresas parceiras |
| Saídas: | Descontos exclusivos oferecidos aos usuários |
| Destino: | Interface do aplicativo CareMe |
| Ação: | O CareMe estabelecerá parcerias com empresas para oferecer descontos exclusivos em produtos e serviços relevantes para os usuários, exibindo essas ofertas na interface do aplicativo para incentivar o uso frequente do serviço. |
| Pré-condição: | Identificação e estabelecimento de parcerias com empresas |
| Pós-condição: | Usuários têm acesso a descontos exclusivos por meio do aplicativo CareMe |
| Efeitos colaterais: | Aumento da fidelidade dos usuários e aumento do uso do aplicativo |

| RQF - 21 | Sistema de Promoções e Descontos para Clientes Frequentes |
|-|-|
| Função: | Implementar um sistema de promoções e descontos para clientes frequentes |
| Descrição: | Este sistema oferece promoções e descontos especiais para usuários frequentes do aplicativo CareMe, incentivando o uso contínuo da plataforma. |
| Entradas: | Dados de uso do aplicativo, preferências do usuário |
| Origem: | Banco de dados do aplicativo CareMe |
| Saídas: | Ofertas de promoções e descontos |
| Destino: | Interface do aplicativo CareMe |
| Ação: | O aplicativo identificará usuários frequentes com base em seu histórico de uso e oferecerá promoções e descontos exclusivos, personalizados de acordo com suas preferências e necessidades. |
| Pré-condição: | Identificação de clientes frequentes e disponibilidade de ofertas promocionais |
| Pós-condição: | Usuários frequentes têm acesso a promoções e descontos especiais, incentivando o uso continuo do aplicativo |
| Efeitos colaterais: | Aumento da fidelidade do cliente e aumento do uso do aplicativo |

| RQF - 22 | Recurso de Geolocalização em Tempo Real |
|-|-|
| Função: | Implementar um recurso de geolocalização em tempo real |
| Descrição: | Este recurso permite aos usuários do aplicativo CareMe acompanhar o cuidador em tempo real, visualizando sua localização enquanto ele se aproxima do local de prestação de serviço. |
| Entradas: | Dados de localização do cuidador |
| Origem: | Dispositivo móvel do cuidador, aplicativo CareMe |
| Saídas: | Informações de localização em tempo real |
| Destino: | Dispositivo móvel do usuário (aplicativo CareMe) |
| Ação: | O aplicativo permitirá que os usuários visualizem a localização do cuidador em tempo real através de um mapa interativo, mostrando sua rota e atualizando continuamente sua posição enquanto se aproxima do local do serviço. |
| Pré-condição: | Ativação do recurso de geolocalização pelo cuidador e consentimento do usuário |
| Pós-condição: | Usuários podem acompanhar o cuidador em tempo real até o local de prestação de serviço |
| Efeitos colaterais: | Nenhum |

| RQF - 23 | Funcionalidade de Lembrete de Medicamentos |
|-|-|
| Função: | Permitir aos usuários configurar lembretes para tomar medicamentos nos horários corretos |
| Descrição: | Esta funcionalidade visa ajudar os usuários a manter sua saúde em dia, lembrando-os de tomar seus medicamentos nos horários prescritos |
| Entradas: | Horários dos medicamentos, tipo de medicamento |
| Origem: | Usuário do aplicativo CareMe |
| Saídas: | Notificações de lembrete |
| Destino: | Dispositivo móvel do usuário (aplicativo CareMe) |
| Ação: | O aplicativo permitirá que os usuários configurem lembretes para cada medicamento, com base nos horários prescritos, e enviará notificações no momento programado para lembrá-los de tomar o medicamento |
| Pré-condição: | Registro dos medicamentos e seus horários de administração no sistema |
| Pós-condição: | Usuários recebem notificações de lembrete nos horários programados para tomar seus medicamentos |
| Efeitos colaterais: | Nenhum |

| RQF - 24 | Consulta Virtual com Profissionais de Saúde |
|-|-|
| Função: | Oferecer uma opção de consulta virtual com profissionais de saúde |
| Descrição: | Esta funcionalidade permite aos usuários realizar consultas médicas ou receber orientações de enfermagem remotamente, sem precisar sair de casa, para facilitar o acesso aos cuidados de saúde |
| Entradas: | Dados do usuário, informações médicas relevantes |
| Origem: | Usuário do aplicativo CareMe |
| Saídas: | Sessão de consulta virtual, orientações médicas |
| Destino: | Dispositivo móvel do usuário (aplicativo CareMe) |
| Ação: | O aplicativo fornecerá uma plataforma para agendar e realizar consultas virtuais com profissionais de saúde, onde os usuários poderão interagir com médicos ou enfermeiros através de chamadas de vídeo ou mensagens, recebendo orientações e diagnósticos adequados |
| Pré-condição: | Agendamento da consulta virtual, registro médico do usuário no sistema |
| Pós-condição: | Usuários recebem orientações médicas ou diagnósticos sem sair de casa, por meio de uma consulta virtual |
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
> - RQNF009 - As contas de usuário devem ser protegidas por senhas [Segurança]
> - RQNF010 - O aplicativo deve ser suportado em hardwares ou softwares de gerações mais antigas [Portabilidade]
> - RQNF011 - O tempo de resposta do aplicativo referente a confirmação de pagamento deve ser igual ou menor que 15 segundos [Velocidade]
> - RQNF012 - O tempo de resposta do aplicativo referente a mensagem de encontro do motorista deve ser igual ou menor que 20  segundos [Velocidade]
> - RQNF013 - O aplicativo deve ter uma interface intuitiva para todos. [Facilidade de uso]
> - RQNF014 - O aplicativo deve ter uma resposta rápida às solicitações. [Velocidade]
> - RQNF015 - O aplicativo deve ter facilidade de atualização e correção. [Robustez]
> - RQNF016 - O aplicativo deve ter uma disponibilidade constante e poucas falhas. [Confiabilidade]
> - RQNF017 - O aplicativo deve garantir a privacidade dos dados dos usuários, seguindo as regulamentações de proteção de dados, como o GDPR e a LGPD. [Privacidade]
> - RQNF018 - O aplicativo deve ser capaz de se integrar facilmente com sistemas de gerenciamento de saúde eletrônica (EHR) para permitir o compartilhamento seguro de informações médicas relevantes entre os cuidadores e os profissionais de saúde. [Interoperabilidade]
> - RQNF019 - O aplicativo deve ser capaz de integrar serviços de apoio para ajuda medica e de segurança do usuário [interoperabilidade]
> - RQNF020 - O aplicativo deve garantir a segurança do usuário ao deixar ele nas mãos de um "desconhecido" [Segurança]
> - RQNF021 - O aplicativo deve implementar as políticas e procedimentos para backup regular de dados do usuário e capacidade de restaurar rapidamente os dados em caso de perda ou corrupção.  [Robustez]
> - RQNF022 - O aplicativo deve oferecer suporte técnico eficiente e serviços de atendimento ao cliente para ajudar os usuários com problemas técnicos, dúvidas ou feedback. [Confiabilidade]
> - RQNF023 - Capacidade do aplicativo de realizar atualizações automáticas de software para garantir que os usuários tenham sempre a versão mais recente e segura do aplicativo. [Confiabilidade]
> - RQNF024 - Os aplicativos devem ser intuitivos e fáceis de usar, principalmente para idosos e deficientes. Isso pode incluir design de interface simples, feedback claro e instruções claras. [Facilidade de uso]

## Matriz de Rastreabilidade
| | US001 | US002 | US003 | US004 | US005 | US006 | US007 | US008 | US009 | US010 | US011 | US012 | US013 | US014 | US015 | US016 | US017 | US018 | US019 | US020 | US021 | US022 | US023 | US024 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01 | | | |x| | | | | | | | | | | | | | | | | | | | |
| RQF-02 |x| | | | | | | | | | | | | | | | | | | | | | | |
| RQF-03 | |x| | | | | | | | | | | | | | | | | | | | | | |
| RQF-04 | | |x| | | | | | | | | | | | | | | | | | | | | |
| RQF-05 | | | | |x| | | | | | | | | | | | | | | | | | | |
| RQF-06 | | | | | | | | |x| | | | | | | | | | | | | | | |
| RQF-07 | | | | | | | | | |x| | | | | | | | | | | | | | |
| RQF-08 | | | | | | | | | | |x| | | | | | | | | | | | | |
| RQF-09 | | | | | | | | | | | |X| | | | | | | | | | | | |
| RQF-10 | | | | | |X| | | | | | | | | | | | | | | | | | |
| RQF-11 | | | | | | |X| | | | | | | | | | | | | | | | | |
| RQF-12 | | | | | | | |X| | | | | | | | | | | | | | | | |
| RQF-13 | | | | | | | | | | | | |x| | | | | | | | | | | |
| RQF-14 | | | | | | | | | | | | | |x| | | | | | | | | | |
| RQF-15 | | | | | | | | | | | | | | |x| | | | | | | | | |
| RQF-16 | | | | | | | | | | | | | | | |x| | | | | | | | |
| RQF-17 | | | | | | | | | | | | | | | | |x| | | | | | | |
| RQF-18 | | | | | | | | | | | | | | | | | |x| | | | | | |
| RQF-19 | | | | | | | | | | | | | | | | | | |x| | | | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | |x| | | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | |x| | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | |x| | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | | |x| |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | | | |x|
| RQNF-01 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-02 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-03 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-04 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-05 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-06 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-07 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-08 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-09 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-10 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-11 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-12 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-13 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-14 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-15 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-16 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-17 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-18 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-19 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-20 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-21 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-22 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-23 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-24 | | | | | | | | | | | | | | | | | | | | | | | |