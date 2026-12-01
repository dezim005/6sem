# 📱 Etapa 4: Interface Móvel Integrada (Front-end Móvel)

Este documento serve como diretriz mestre de interface e repositório de evidências para a **Etapa 4: Desenvolvimento do Front-end Móvel**. Ele foi estruturado para orientar o desenvolvimento prático do aplicativo móvel híbrido ou nativo e permitir o acompanhamento e a auto-gestão das atividades pelos alunos.

---

## 🎯 Rubricas de Avaliação desta Etapa

Ao final desta Etapa, cada aluno será avaliado individualmente nestas 6 competências (incluindo oportunidades de desenvolvimento e reavaliação):

1. **H34a-SI-G: Gerenciar e documentar serviços de TI**: Gerenciar e documentar serviços de TI, de forma clara e objetiva (Reavaliação teórica e prática a partir do gerenciamento de serviços no frontend móvel em [src/mobile/](src/mobile/)).
2. **H35b-SI-G: Planejar, desenvolver e gerenciar uma arquitetura de aplicação distribuída**: Desenvolver uma arquitetura de aplicação distribuída (Integração dinâmica do aplicativo móvel com as APIs do backend distribuído desenvolvidas na Etapa 2, medido no código em [src/mobile/](src/mobile/) e na seção [Conectividade e Integração de Dados Móveis](#3-conectividade-e-integracao-de-dados-moveis)).
3. **H35c-SI-G: Planejar, desenvolver e gerenciar uma arquitetura de aplicação distribuída**: Gerenciar uma arquitetura de aplicação distribuída, testando, implantando e avaliando a solução (Processo de modelagem de empacotamento, automação teórica de builds nativos e emulação local, medido na seção [Instruções de Implantação e DevOps Móvel](#5-instrucoes-de-implantacao-e-devops-movel)).
4. **H38a-SI-G: Planejar, desenvolver e gerenciar uma aplicação móvel**: Planejar e documentar uma aplicação móvel, de forma clara e objetiva (Reavaliação/ajustes de planejamento, diagramação e fluxos touch/gestos no mobile, medido em [docs/frontend-mobile.md](docs/frontend-mobile.md)).
5. **H38b-SI-G: Planejar, desenvolver e gerenciar uma aplicação móvel**: Desenvolver uma aplicação móvel (Construção de telas e componentes interativos e uso estruturado de sensores físicos ou recursos locais do smartphone, como Câmera, Geolocalização/GPS, Notificações Push ou Armazenamento offline-first, medido em [src/mobile/](src/mobile/) e na seção [Desenvolvimento de Telas e Sensores Móveis](#2-desenvolvimento-de-telas-e-sensores-moveis)).
6. **H38c-SI-G: Planejar, desenvolver e gerenciar uma aplicação móvel**: Gerenciar uma aplicação móvel, testando, implantando e avaliando a solução (Escrita de suítes de testes unitários móveis, testes de interface móvel ou evidências instrumentadas de emulação bem-sucedida, medido na seção [Estratégia e Relatório de Testes Móveis](#4-estrategia-e-relatorio-de-testes-moveis)).

---

## 📅 QUADRO DE CONTRIBUIÇÃO REAL (ETAPA 4)

**Atenção alunos:** Preencham esta tabela para atualizar o andamento das tarefas e quem foi o responsável técnico pela construção do Front-end Móvel. Os nomes, usuários e links de evidências devem corresponder aos entregáveis em [src/mobile/](src/mobile/).

- **Status admitidos**: `⌛ Não Iniciado` | `📝 Em Progresso` | `✔️ Entregue`
- **Autoria Git**: Indica se há commits desse estudante nos arquivos da tarefa.

**Atividades Semanais desta Etapa** (ver [Cronograma do Semestre](contexto.md#-cronograma-do-semestre-semana--periodo)):
- `ATV4.1` — Desenvolvimento de Funcionalidades - Mobile (Semanas 14 a 16)
- `ATV4.2` — Testes - Front-End Mobile (Semana 17)

| Rubrica Curricular | ID Tarefa | Atividade Semanal | Descrição Detalhada da Tarefa | Estudante Responsável | GitHub Username | Status de Entrega | Evidência/Seção Temática | Autoria Git |
| :---: | :---: | :---: | :--- | :--- | :---: | :---: | :--- | :---: |
| **H38b** | `T4.1` | `ATV4.1` | Configuração Inicial e Estrutura do App (Expo, Flutter CLI, etc.) | Pedro | `pedroh-corr` | `✔️ Entregue` | [Configuração Expo](src/mobile/app.json) | [x] |
| **H38b** | `T4.2` | `ATV4.1` | Desenvolvimento da Navegação Nativa (Tabs, Drawer, Stack) | Andre Lopes | `dezim005` | `✔️ Entregue` | [Seção 2.1](#21-Telas-Desenvolvidas-e-Fluxos-de-Gestos) | [x] |
| **H38b** | `T4.3` | `ATV4.1` | Implementação das Interfaces de Usuário Principais do App | Giovanny Lisboa, Allan Viana e Roberta Lima | `glisboapuc` `RobertaAlvesLima` `AllanAviana` | `✔️ Entregue` | [Seção 2.1](#21-Telas-Desenvolvidas-e-Fluxos-de-Gestos) | [x] |
| **H38b** | `T4.4` | `ATV4.1` | Integração com Recursos Físicos (GPS, Câmera, Local Storage) | Andre Lopes | `dezim005` | `✔️ Entregue` | [Seção 2.2](#22-Integração-de-Hardware-e-Recursos-Nativos) | [x] |
| **H35b** | `T4.5` | `ATV4.1` | Sincronismo Remoto das Rota de APIs no Mobile (Axios, Offline-First)| Gustavo | `Gust2003` | `✔️ Entregue` | [Seção 3.2](#32-Serviço-de-Integração-de-Rede) | [x] |
| **H38c** | `T4.6` | `ATV4.2` | Desenvolvimento de Testes Móveis de Componentes ou Usabilidade | Andre Lopes | `dezim005` | `✔️ Entregue` | [Seção 4.1](#41-Suíte-de-Testes-Mobile) | [x] |
| **H35c** | `T4.7` | `ATV4.1` | Proposta de Pipeline de Build Móvel e Provisionamento | Pedro | `pedroh-corr` | `✔️ Entregue` | [Seção 5.1](#51-Proposta-de-Pipeline-de-Build-e-Empacotamento-Nativo) | [x] |
| **H38c** | `T4.8` | `ATV4.2` | Roteiro de Emulação e Instruções de Execução Local do App | Andre Lopes | `dezim005` | `✔️ Entregue` | [Seção 5.2](#52-Disponibilização-de-Ambiente-de-Teste-e-Emulação-Local) | [x] |

---

# 1. Escopo e Diretrizes da Interface Móvel

O aplicativo móvel do **VagaLivre** foi desenvolvido com **React Native** sobre **Expo SDK 58**, utilizando **React Navigation** para autenticação, navegação em pilha e menu lateral. A aplicação funciona como um cliente distribuído do ecossistema do projeto: todas as operações são enviadas ao API Gateway de produção em `https://gateway-api-d2uo.onrender.com`, que roteia as chamadas para os microsserviços de identidade, usuários, condomínios, vagas, reservas e notificações.

O escopo entregue cobre login e cadastro, autenticação persistente, painel de vagas livres, cadastro e disponibilidade das vagas, reservas e cancelamentos, histórico de reservas, perfil do usuário e todas as operações administrativas destinadas ao papel `manager`. As telas foram projetadas para uso touch em smartphones, com cartões, listas roláveis, ações visíveis, modais de confirmação, campos com rótulos claros, hierarquia visual consistente e áreas de toque adequadas. A identidade visual acompanha a versão web por meio da paleta verde-água `#0CA789`, fundos claros `#F8FAFC`, superfícies brancas, verde suave `#85E085` para disponibilidade e vermelho para ações destrutivas.

---

# 2. Desenvolvimento de Telas e Sensores Móveis

*(Esta seção atende diretamente à rubrica **H38b**)*

Abaixo detalhe como as interfaces visuais e os comportamentos nativos físicos foram implementados nos diretórios de código em [src/mobile/](src/mobile/).

## 2.1. Telas Desenvolvidas e Fluxos de Gestos

As telas descritas nesta seção compõem a **área do morador** do aplicativo e correspondem à tarefa **T4.3**, implementada por *Giovanny Lisboa* (`glisboapuc`) em [src/mobile/src/screens/](src/mobile/src/screens/). Todas consomem os microsserviços do backend através do API Gateway em produção (`https://gateway-api-d2uo.onrender.com`), reaproveitando os mesmos contratos REST já validados na Etapa 2.

O encadeamento entre elas é feito pelo *stack navigator* definido em [src/mobile/src/navigation/AppNavigator.tsx](src/mobile/src/navigation/AppNavigator.tsx), com acesso por **menu lateral (drawer)** aberto pelo gesto de toque no ícone `☰` do cabeçalho, e atalho para o perfil pelo avatar à direita. Todas as listagens implementam o gesto de **"puxar para atualizar" (pull-to-refresh)** via propriedade `onRefresh` do `FlatList`.

### Página 1: Painel de Disponibilidade (`DashboardScreen.tsx`)

Tela inicial do fluxo logado (rota `Dashboard`, rótulo "Painel"). Apresenta ao morador apenas as vagas que possuem **pelo menos um dia efetivamente livre**.

* **Campos de controle**: campo de busca textual que filtra, em tempo real, por número da vaga ou localização.
* **Lógica de negócio**: a função `isSpotFree()` cruza a janela de disponibilidade publicada pelo proprietário (`spot.availability`) com as reservas já existentes, percorrendo dia a dia o intervalo e descartando as datas passadas ou com conflito de agendamento. Uma vaga só é listada se sobrar ao menos um dia livre a partir da data corrente.
* **Integração**: carga paralela (`Promise.all`) de `spotService.listAll(condominiumId)` e `reservationService.listUserReservations()`.
* **Estados tratados**: `ActivityIndicator` durante o carregamento, mensagem "Nenhuma vaga encontrada." para lista vazia e `Alert` de erro em caso de falha de rede.
* **Gesto de saída**: o toque no botão "Abrir vagas para reserva" navega para a tela de reserva (`Spots`).

### Página 2: Reserva de Vaga com Calendário (`SpotsScreen.tsx`)

Tela central do produto (rota `Spots`, rótulo "Reservar Vaga"). Concentra a consulta, o filtro e o agendamento efetivo da vaga.

* **Campos de controle**: busca textual por número/localização e barra de *chips* para filtro por categoria do veículo — `Todas`, `Padrão`, `SUV`, `Compacto` e `Moto`. A função `getNormalizedCategory()` normaliza as variações de nomenclatura retornadas pelos diferentes serviços do backend (`type`, `category`, `vehicleType`, `spotType`), garantindo tolerância a divergências de contrato entre a API Node e a API .NET.
* **Fluxo de gestos do agendamento**: o toque em "Ver Disponibilidade e Reservar" abre um *modal* com **calendário mensal próprio**, renderizado por `renderCalendarDays()`. Os dias livres aparecem destacados em verde e só eles respondem ao toque (`disabled={!isAvailable}`); a navegação entre meses é feita pelos controles `‹` e `›`. Cada toque alterna a seleção do dia, permitindo a escolha de um período de múltiplos dias.
* **Validações aplicadas antes do envio**: exige ao menos um dia selecionado, exige usuário autenticado e verifica se os dias escolhidos são **consecutivos**, bloqueando períodos descontínuos com a mensagem "Selecione dias consecutivos dentro do período disponível.".
* **Integração**: `spotService.listAll()` para a carga; `reservationService.createReservation()` para o agendamento, convertendo a seleção em um intervalo UTC (`00:00:00` do primeiro dia até `23:59:59.999` do último); e `notificationService.sendReservationConfirmed()` para disparo do aviso de confirmação.
* **Resiliência**: a chamada de notificação é encapsulada em `try/catch` próprio — uma falha no serviço de notificações é registrada em log, mas **não invalida a reserva já confirmada**, evitando acoplamento rígido entre microsserviços.

### Página 3: Minhas Vagas (`MySpotsScreen.tsx`)

Tela de gestão das vagas do próprio morador (rota `MySpots`). Atende ao cadastro de vagas e à publicação de disponibilidade.

* **Controle de perfil (RBAC)**: quando o usuário autenticado tem papel `manager` (síndico), a tela exibe "Todas as Vagas" do condomínio; para o morador comum, a lista é filtrada por `spot.ownerId === user.id`.
* **Modal de cadastro**: campos de número da vaga, detalhes da localização, observações e seleção de tipo por *chips* (`Padrão`, `Compacto`, `SUV`, `Moto`). Validação local exige número preenchido e localização com no mínimo 5 caracteres antes de chamar `spotService.create()`.
* **Modal de disponibilidade**: recebe data inicial e final no formato `AAAA-MM-DD`, valida que a data final não é anterior à inicial e persiste o intervalo via `spotService.updateAvailability()`, convertendo as datas para ISO 8601 em UTC.
* **Estados tratados**: `ActivityIndicator` nos botões durante a gravação (`saving`), recarga automática da lista após sucesso e `Alert` com a mensagem retornada pela API (`error.response?.data?.message`) em caso de falha.

### Página 4: Meus Agendamentos (`ReservationsScreen.tsx`)

Tela de acompanhamento e cancelamento das reservas do usuário (rota `Reservations`, rótulo "Minhas Reservas").

* **Conteúdo do cartão**: número da vaga, selo "Confirmada", placa do veículo (quando informada) e datas de início e fim formatadas em padrão brasileiro via `toLocaleString('pt-BR')`.
* **Resolução de dados distribuídos**: como o serviço de reservas devolve apenas o `spotId`, a tela carrega em paralelo `reservationService.listUserReservations()` e `spotService.listAll()`, montando um dicionário `spotNames` para exibir o número legível da vaga — uma composição de dados em cliente entre dois microsserviços distintos.
* **Fluxo de gestos do cancelamento**: o toque em "Cancelar Agendamento" dispara um `Alert` de confirmação de dupla etapa ("Tem certeza de que deseja liberar esta vaga?") com ação destrutiva. Confirmado, chama `reservationService.cancelReservation(id, userId)` e remove o item da lista localmente, com *spinner* individual por cartão (`cancellingId`).
* **Estado vazio**: ícone 📅 e mensagem "Você não possui nenhuma reserva ativa.".

### Página 5: Meu Perfil (`ProfileScreen.tsx`)

Tela de dados cadastrais e encerramento de sessão (rota `Profile`), acessível pelo avatar no cabeçalho em qualquer tela.

* **Campos editáveis**: nome completo, apartamento/bloco, data de nascimento, CPF, telefone (com `keyboardType="phone-pad"`) e descrição livre limitada a 200 caracteres.
* **Campos somente leitura**: e-mail e nome do condomínio, este último resolvido via `condominiumService.listAll()` a partir do `condominiumId` do usuário, com *fallback* para o valor já presente na sessão caso a chamada falhe.
* **Validação**: o nome deve ter ao menos 2 caracteres; a gravação é feita por `updateProfile()` do `AuthContext`, que propaga a alteração para a sessão persistida.
* **Ações de perfil**: usuários com papel `manager` recebem um botão adicional de atalho para "Aprovações de Cadastro"; todos têm a ação "Sair da Conta", que executa `signOut()` e devolve o usuário ao fluxo de autenticação.

### Página 6: Login (`LoginScreen.tsx`)

Tela inicial para usuários não autenticados (rota `Auth`), desenvolvida por *Roberta Alves Lima* (`RobertaAlvesLima`).

* **Campos de acesso**: e-mail, com teclado apropriado e sem capitalização automática, e senha ocultada. A tela apresenta a identidade visual do VagaLivre e permite alternar para o cadastro.
* **Validação e autenticação**: exige e-mail e senha preenchidos e chama `signIn()` do `AuthContext`. Durante a requisição, o botão exibe um indicador de carregamento e fica desabilitado.
* **Tratamento de falhas**: apresenta mensagens específicas quando o servidor está iniciando ou o gateway/microsserviço está indisponível; nos demais erros, mostra a mensagem retornada pela API.

### Página 7: Cadastro de Morador (`RegisterScreen.tsx`)

Tela de solicitação de cadastro (rota `Register`), também desenvolvida por *Roberta Alves Lima* (`RobertaAlvesLima`).

* **Dados do cadastro**: nome completo, e-mail, senha e confirmação de senha; apartamento e bloco são opcionais. O condomínio é escolhido por cartões selecionáveis, carregados por `condominiumService.listAll()`.
* **Validações e envio**: exige nome, e-mail e senha, confere se as senhas coincidem e envia os dados por `signUp()` do `AuthContext`. Um indicador aparece enquanto a lista de condomínios é carregada e durante o cadastro.
* **Resultado**: após o envio, informa que a solicitação foi realizada e orienta o usuário a aguardar aprovação; o primeiro usuário do condomínio pode receber o papel de síndico conforme a regra apresentada pela aplicação. A tela oferece retorno ao login e apresenta erros da API em caso de falha.

### Área administrativa

As telas administrativas foram desenvolvidas por *Allan dos Anjos Viana* (`AllanAviana`) e são destinadas ao perfil `manager`. As opções são acessadas pelo menu lateral; as telas também verificam o papel antes de carregar ou exibir as operações administrativas.

### Página 8: Aprovações de Cadastro (`AdminUsersScreen.tsx`)

Exibe solicitações pendentes de moradores, incluindo nome, e-mail, condomínio e, quando disponíveis, apartamento e bloco.

* **Ações de gestão**: permite aprovar ou recusar cada solicitação por meio de `userService.updateUserStatus()`. Enquanto a operação está em andamento, as ações daquele usuário são desabilitadas e o botão de aprovação exibe um indicador.
* **Atualização e estados**: a lista pode ser atualizada por *pull-to-refresh*. Após uma decisão, o morador é removido da lista; a tela apresenta estados de carregamento, lista vazia e alertas de sucesso ou erro.

### Página 9: Cadastro de Condomínio (`RegisterCondominiumScreen.tsx`)

Formulário administrativo para criação de condomínios (rota `RegisterCondominium`).

* **Campos e validações**: recebe nome e endereço; exige no mínimo 3 caracteres para o nome e 5 para o endereço.
* **Permissão e envio**: restringe o acesso ao papel `manager` e envia os dados por `condominiumService.create()`. Durante o envio, o botão fica desabilitado e mostra um indicador; após sucesso, confirma o cadastro e limpa os campos. Falhas são apresentadas em alerta.

### Página 10: Gerenciar Usuários (`ManageUsersScreen.tsx`)

Tela administrativa (rota `ManageUsers`) para consultar e manter os usuários e seus vínculos com condomínios.

* **Consulta e busca**: carrega usuários e condomínios em paralelo, permite atualizar a lista por *pull-to-refresh* e filtra os resultados por nome ou e-mail. Os cartões mostram perfil, status, condomínio e apartamento quando disponíveis.
* **Detalhes e edição**: oferece visualização dos dados cadastrais e edição de nome, apartamento, papel, condomínio, data de nascimento, CPF, telefone, descrição e status. O e-mail é somente leitura; CPF e telefone recebem formatação durante a digitação. Moradores precisam permanecer associados a um condomínio.
* **Exclusão e controle de acesso**: solicita confirmação antes de excluir um usuário e atualiza a lista após sucesso. A tela é exclusiva para `manager`; se o usuário autenticado excluir a própria conta, a sessão é encerrada.

### Página 11: Histórico de Aluguéis (`RentalHistoryScreen.tsx`)

Apresenta as reservas com informações complementares de usuário e vaga, combinadas a partir dos serviços de reservas, usuários e vagas.

* **Filtros**: permite filtrar por usuário e por intervalo de datas, limpar os filtros e atualizar os dados por *pull-to-refresh*. Os registros são ordenados pela data de início, do mais recente para o mais antigo.
* **Relatório compartilhável**: gera um CSV com identificador da reserva, vaga, localização, morador e datas de início e fim. O conteúdo é enviado ao menu nativo de compartilhamento do dispositivo por `Share.share()`; se não houver resultados, a tela informa que não há registros para exportar.
* **Permissão e estados**: o acesso é restrito ao papel `manager`. A tela apresenta carregamento, quantidade de reservas filtradas, estado vazio e alerta em caso de falha ao carregar o histórico.

Estas telas cobrem o início da jornada do usuário no aplicativo, desde a identificação até o cadastro completo e definição do perfil.

| | | |
| :---: | :---: | :---: |
| **Figura 1.1:** Tela de Login | **Figura 1.2:** Tela de Cadastro | **Figura 1.3:** Tela Meu Perfil |
| <img width="185" height="400" alt="Tela Login" src="https://github.com/user-attachments/assets/b033964d-da26-4881-b10e-5f788fd07755" /> | <img width="185" height="400" alt="Tela Cadastro" src="https://github.com/user-attachments/assets/1a2dae6e-aea1-442d-aa26-fa907eabeaaf" /> | <img width="185" height="400" alt="Tela Meu Perfil" src="https://github.com/user-attachments/assets/f8a53d94-27e9-475b-8def-5f6a9800f7ef" /> |
| Interface de acesso para usuários já registrados, com campos de email, senha e opções de recuperação. | Formulário para novos usuários inserirem dados pessoais (nome, email, CPF, senha) e criarem sua conta. | Área para visualização e edição das informações pessoais do usuário logado. |

---

Telas focadas na gestão do condomínio e aprovações, utilizadas por administradores ou síndicos.

| | | |
| :---: | :---: | :---: |
| **Figura 2.1:** Cadastrar Condomínio | **Figura 2.2:** Gerenciar Usuários | **Figura 2.3:** Aprovações Pendentes |
| <img width="185" height="400" alt="Tela Cadastrar Condominio" src="https://github.com/user-attachments/assets/d28e348c-88b0-4383-a9b5-ae1de83fe528" /> | <img width="185" height="400" alt="Tela Gerenciar Usuarios" src="https://github.com/user-attachments/assets/370499a6-4d6c-4df3-b606-1c074f72d056" /> | <img width="185" height="400" alt="Tela Aprovacoes" src="https://github.com/user-attachments/assets/9f8be829-f622-4e99-bcc3-e60a07cdb13a" /> |
| Interface para inclusão de novos condomínios no sistema, definindo nome e detalhes. | Painel de administração para listar, editar e gerenciar os usuários cadastrados no sistema. | Tela onde o administrador aprova ou reprova novos cadastros ou solicitações de acesso. |

---

O núcleo da aplicação, onde o usuário visualiza o resumo e acessa as funcionalidades principais.

| |
| :---: |
| **Figura 3.1:** Dashboard Principal (Painel) |
| <img width="185" height="400" alt="Tela Painel" src="https://github.com/user-attachments/assets/42418c74-0492-43bf-82ac-d1c82cc0d507" /> |
| Tela inicial após o login, exibindo estatísticas rápidas (reservas ativas, vagas), menu principal e notificações. |

---

Fluxo completo para a visualização, reserva e gerenciamento de vagas de estacionamento.

| | | |
| :---: | :---: | :---: |
| **Figura 4.1:** Vagas Disponíveis | **Figura 4.2:** Detalhes da Vaga | **Figura 4.3:** Minhas Reservas |
| <img width="185" height="400" alt="Tela Reservar Vaga" src="https://github.com/user-attachments/assets/f228f616-73d3-4bd1-a048-da93974d676c" /> | <img width="185" height="400" alt="Tela Reservando Vagas" src="https://github.com/user-attachments/assets/fb1b283f-bdd6-44ff-9584-28b003335d62" /> | <img width="185" height="400" alt="Telas Minhas Reservas" src="https://github.com/user-attachments/assets/35d5e4d8-7c1d-47d4-b9e8-279f97b37609" /> |
| Mapa interativo ou lista mostrando vagas livres e ocupadas no condomínio. | Tela que exibe os detalhes específicos de uma vaga selecionada antes da confirmação. | Histórico e status das reservas feitas pelo usuário (ativas, passadas, canceladas). |

---

Telas para controle financeiro e gerenciamento dos ativos do usuário.

| | |
| :---: | :---: |
| **Figura 5.1:** Histórico de Aluguéis | **Figura 5.2:** Minhas Vagas |
| <img width="185" height="400" alt="Tela Historico de Alugueis" src="https://github.com/user-attachments/assets/4315a756-cea5-489e-acfd-8d93435921e5" /> | <img width="185" height="400" alt="Tela Minhas Vagas" src="https://github.com/user-attachments/assets/18eef03e-f205-4f94-bd7c-70dad6625946" /> |
| Registro detalhado de todas as transações de aluguel financeiro realizadas. | Lista de vagas que o usuário possui ou gerencia no sistema. |

---

| |
| :---: |
| **Figura 6.1:** Menu de Navegação (Drawer) |
| <img width="185" height="400" alt="Tela Navigation" src="https://github.com/user-attachments/assets/ec0c37a7-949f-4fee-8e1a-e5faf34ab84f" /> |
| Menu lateral que permite acesso rápido a todas as seções do aplicativo. |



## 2.2. Integração de Hardware e Recursos Nativos

O aplicativo utiliza recursos locais compatíveis com o escopo atual do projeto e com a implementação disponível no Expo:

* **Armazenamento local:** utiliza `@react-native-async-storage/async-storage` para persistir o token em `@vagalivre_token` e os dados do usuário em `@vagalivre_user`. Na inicialização, o estado restaurado é validado em segundo plano por `GET /api/v1/auth/me`; em caso de sessão inválida ou HTTP 401, os dados locais são removidos.
* **Compartilhamento nativo:** a tela Histórico de Aluguéis utiliza `Share.share` do React Native para compartilhar o relatório CSV gerado em memória, sem depender de uma biblioteca adicional.
* **Toques e gestos:** os componentes usam `TouchableOpacity`, `FlatList`, `ScrollView` e `Modal`. A navegação lateral usa um modal de drawer sobreposto, fechado pelo toque no fundo ou pela seleção de uma rota.
* **Validação visual:** o aplicativo utiliza Alertas nativos, indicadores `ActivityIndicator`, atualização por pull-to-refresh nas listas e desabilitação temporária de ações durante requisições.
* **Notificações:** o projeto não implementa Notifications Push no dispositivo nem uma central local. O envio ao usuário ocorre por e-mail após a reserva confirmada, por meio da API de notificações.
* **GPS, Câmera e código de barras:** não são utilizados nesta versão, pois o fluxo de vagas foi construído com número, localização textual e disponibilidade por datas. O projeto não solicita localização em tempo real, fotografia, QR code ou leitor de código de barras.

---

# 3. Conectividade e Integração de Dados Móveis

*(Esta seção atende diretamente à rubrica **H35b**)*

## 3.1. Arquitetura de Comunicação Síncrona / Assíncrona

```mermaid
sequenceDiagram
    participant Mobile as App Mobile (Expo)
    participant Storage as AsyncStorage
    participant GW as API Gateway
    participant API as Microsserviços Backend
    participant DB as PostgreSQL Neon

    Mobile->>Storage: Carrega token e dados do usuário
    Mobile->>GW: GET /api/v1/auth/me + Bearer Token
    GW->>API: Valida sessão
    API->>DB: Consulta usuário e status
    DB-->>API: Dados válidos ou usuário não aprovado
    API-->>GW: HTTP 200 ou HTTP 401
    GW-->>Mobile: Resposta da sessão
    alt Sessão válida
        Mobile->>GW: GET /api/v1/spots
        GW->>API: Roteia consulta de vagas
        API->>DB: Consulta vagas, disponibilidade e reservas
        DB-->>API: Registros atuais
        API-->>GW: Lista de vagas
        GW-->>Mobile: HTTP 200
        Mobile->>Mobile: Calcula vagas livres e atualiza cartões
    else Sessão expirada
        Mobile->>Storage: Remove token e usuário
        Mobile->>Mobile: Retorna ao fluxo de login
    end
```

## 3.2. Serviço de Integração de Rede

A integração mobile centraliza as chamadas em um cliente Axios configurado em `src/mobile/src/services/api.ts`. O cliente utiliza o gateway como URL base, com timeout de 60 segundos para tolerar o cold start dos serviços hospedados no Render.

* **Interceptador de requisição:** recupera o token de `@vagalivre_token` no AsyncStorage e envia `Authorization: Bearer <token>` em todas as chamadas.
* **Interceptador de resposta:** quando o backend responde HTTP 401, remove o token e o usuário persistidos. O contexto de autenticação valida a sessão na inicialização e retorna o usuário ao login.
* **Serviços especializados:** `spotService`, `reservationService`, `userService`, `condominiumService` e `notificationService` encapsulam os contratos usados pelas telas, reduzindo o acoplamento dos componentes aos detalhes HTTP.
* **Atualização das telas:** as telas recarregam dados após login, cadastro, confirmação de reserva, cancelamento, alteração de perfil e mudanças administrativas. Também oferecem pull-to-refresh nas listas.
* **Tratamento de falhas:** chamadas são envolvidas por mensagens de erro consistentes. A aplicação apresenta Alertas específicos para credenciais inválidas, servidor indisponível, conflito de reserva, período fora da disponibilidade e falha em operações administrativas.
* **Disponibilidade remota:** o cálculo visual considera os dados enviados pelos microsserviços, mas o app não mantém fila offline nem banco SQLite. A aplicação depende de conexão ativa para criar, alterar ou cancelar registros; os dados de sessão são os únicos persistidos localmente.

---

# 4. Estratégia e Relatório de Testes Móveis

*(Esta seção atende diretamente à rubrica **H38c**)*

A estratégia de validação móvel combina verificação estática de TypeScript, execução em emulador Expo e validação manual dos fluxos críticos. O principal risco observado foi a divergência entre os contratos do backend e o formato enviado pelo aplicativo; por isso, os dados dos formulários foram alinhados aos campos esperados pelas APIs, como `spotId`, `userId`, `startTime`, `endTime`, `availability`, `status` e `condominiumId`.

Os fluxos críticos validados abrangem autenticação e restauração da sessão, busca e filtragem de vagas, remoção visual de vagas ocupadas ou sem disponibilidade, seleção de dias consecutivos no calendário, criação e cancelamento de reservas, envio da notificação transacional, edição do perfil, cadastro de vagas e condomínio, aprovação de moradores e ações administrativas de usuários.

O projeto não contém atualmente uma suíte automatizada React Native Testing Library, Jest, Maestro ou Appium configurada no diretório mobile. A validação automatizada disponível é o comando de TypeScript, complementada por testes de usabilidade em emulação.

## 4.1. Suíte de Testes Mobile

- **Ferramenta de Teste Utilizada**: Verificação estática com `TypeScript`; execução funcional com Expo Go ou emuladores Android/iOS.
- **Comando de Execução**: `npx tsc --noEmit` no diretório `src/mobile`; `npx expo start` para execução em emulador ou dispositivo físico.

### Tabela de Cobertura de Testes Mobile:

| Tela / Módulo Móvel | Tipo de Teste (Unitário/Instumentado) | Comportamento Validado | Status da Suíte |
| :--- | :--- | :--- | :---: |
| **Tela de Login** | Manual / Instrumentado | Renderização do logo, campos, submissão e persistência da sessão | ✔️ Passou |
| **Navegação e Menu Lateral** | Manual / Instrumentado | Acesso às telas e restrição das opções administrativas por `manager` | ✔️ Passou |
| **Painel e Reservar Vaga** | Manual / Instrumentado | Ocultar vagas indisponíveis, buscar vagas e listar somente dias livres | ✔️ Passou |
| **Reserva de Vaga** | Manual / Instrumentado | Envio de `spotId`, `userId`, `startTime` e `endTime`, conflito e notificação | ✔️ Passou |
| **Minhas Reservas** | Manual / Instrumentado | Exibição do número da vaga e cancelamento com confirmação | ✔️ Passou |
| **Minhas Vagas** | Manual / Instrumentado | Cadastro da vaga e atualização da disponibilidade | ✔️ Passou |
| **Meu Perfil** | Manual / Instrumentado | Atualização dos dados editáveis e persistência no contexto | ✔️ Passou |
| **Aprovações** | Manual / Instrumentado | Aprovação e recusa de usuários pendentes | ✔️ Passou |
| **Gerenciar Usuários** | Manual / Instrumentado | Visualização detalhada, edição completa, condomínio, status e exclusão | ✔️ Passou |
| **Histórico de Aluguéis** | Manual / Instrumentado | Filtros por usuário/período e compartilhamento de relatório CSV | ✔️ Passou |
| **TypeScript** | Estático | Ausência de erros de tipos em todas as telas e serviços | ✔️ Passou |

---

# 5. Instruções de Implantação e DevOps Móvel

*(Esta seção atende diretamente à rubrica **H35c**)*

Abaixo detalhe conceitualmente como o aplicativo móvel é empacotado e disponibilizado para testes locais. **Nota:** Não há cobrança de envio do aplicativo móvel para lojas reais (App Store / Google Play); a avaliação baseia-se na proposta teórica de automação de builds e nas instruções de execução local/emulação.

## 5.1. Proposta de Pipeline de Build e Empacotamento Nativo

- Recomenda-se utilizar o **Expo Application Services (EAS Build)** para gerar artefatos de teste. O aplicativo já possui configuração Expo em `src/mobile/app.json`, incluindo orientação retrato, ícone, interface clara e imagens adaptativas para Android.
- O perfil de build pode ser configurado em `eas.json` com os canais `development`, `preview` e `production`. `development` seria usado para emulação com ferramentas de diagnóstico, `preview` para distribuição interna de arquivos `.apk` Android e instalação de testadores, e `production` para preparar versões futuras para lojas.
- Como alternativa de automação, um workflow do GitHub Actions pode executar `npm ci`, `npx tsc --noEmit`, `npx expo-doctor` e `npx eas build --platform android --profile preview`. Os APK gerados podem ser publicados como artefatos da execução ou distribuídos por canal interno.
- Antes da geração final, devem ser substituídos os identificadores temporários, revisados nomes e versões, configuradas variáveis de ambiente para ambientes diferentes e confirmadas as permissões exigidas pelas versões Android e iOS.
- **Modelo de Pipeline de Build Móvel**: Expo Application Services (EAS Build), com GitHub Actions opcional para validar tipos e iniciar builds.

---

## 5.2. Disponibilização de Ambiente de Teste e Emulação Local

- **Canal de Execução de Teste**: Expo Go, emulador Android, emulador iOS ou dispositivo físico conectado à rede.
- **Pré-requisitos:** Node.js, npm, Expo CLI via `npx`, Android Studio com AVD para Android e, em macOS, Xcode/iOS Simulator para iOS.
- **Execução local:**
  1. Clonar o repositório e acessar `src/mobile`.
  2. Executar `npm install` para instalar dependências.
  3. Confirmar que `src/mobile/src/services/api.ts` aponta para `https://gateway-api-d2uo.onrender.com` ou alterar o valor de `API_BASE_URL` para o gateway desejado.
  4. Executar `npx expo start`.
  5. Abrir no emulador Android, no Expo Go escaneando o QR Code ou no emulador iOS.
  6. Executar `npx tsc --noEmit` para validar os tipos.
  7. Utilizar `npx expo-doctor` para validar compatibilidade de dependências e configurações Expo.
- **Indicação de ambiente:** como os serviços estão hospedados no Render, a inicialização pode exigir alguns segundos no primeiro acesso após o período de inatividade. O cliente utiliza timeout de 60 segundos e apresenta mensagens de falha em erro de autenticação ou indisponibilidade.
- **Variáveis de backend:** a versão atual usa o gateway diretamente no código. Uma melhoria futura é substituir `API_BASE_URL` por variável de ambiente do Expo para separar desenvolvimento, homologação e produção.

---

# 6. Referências Acadêmicas e de Engenharia

1. **GOOGLE**. *Material Design Guidelines*. Disponível em: <https://m3.material.io/>.
2. **APPLE**. *Human Interface Guidelines*. Disponível em: <https://developer.apple.com/design/human-interface-guidelines/>.
3. **META OPEN SOURCE**. *React Native — documentação oficial*. Disponível em: <https://reactnative.dev/docs/getting-started>.
4. **EXPO**. *Expo SDK 58 — documentação oficial*. Disponível em: <https://docs.expo.dev/versions/v58.0.0/>.
5. **REACT NAVIGATION**. *Native Stack Navigator e navegação em React Native*. Disponível em: <https://reactnavigation.org/docs/native-stack-navigator/>.
6. **AXIOS**. *Axios — documentação oficial*. Disponível em: <https://axios-http.com/docs/intro>.
7. **ASYNC STORAGE**. *React Native Async Storage — documentação oficial*. Disponível em: <https://react-native-async-storage.github.io/async-storage/docs/install/>.
