
Esta página contempla a documentação técnica do projeto HabitsTodo, considerando algumas estruturas, decisões e fluxos importantes da aplicação.

## Conteúdos

- [Estrutura do projeto](#estrutura-do-projeto)
  - [Diretórios](#diretórios)
  - [Arquitetura](#arquitetura)
- [Fluxos de autenticação e autorização](#fluxos-de-autenticação-e-autorização)
  - [Google](#google)
    - [Diagrama de autenticação e autorização](#diagrama-de-autenticação-e-autorização)
    - [Configurando a integração google para testes locais](#configurando-a-integração-google-para-testes-locais)
- [Logs da aplicação](#logs-da-aplicação)
- [Contribuindo com o projeto](#contribuindo-com-o-projeto)
  - [Fluxo de trabalho](#fluxo-de-trabalho)
  - [Pull requests](#pull-requests)

## Estrutura do projeto

### Diretórios

As pastas referentes aos pacotes e implementações do projeto estão descritas a seguir, considerando-as a partir da raiz do repositório:

- [`./cmd/habits-todo-backend/main.go`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/cmd/habits-todo-backend): Diretório com o arquivo base de execução do projeto, sendo o ponto de entrada para inicializar a API HabitsTodo. O HabitsTodo é um projeto **_API First_**, ou seja, todas as funcionalidades do projeto possuem como ponto de entrada um *endpoint* da API;

- [`./internal`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal): Implementações internas e definições relativas à API e domínio do projeto. As implementações presentes nesse diretório se limitam apenas ao projeto habits-todo-backend e nunca são expostos para outros contextos;

  - [`./internal/api`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api): Implementação dos componentes de API (Controladores, rotas, middlewares, services e parsers de request ou response);

    - [`./internal/api/route`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/route): Os arquivos deste diretório são importados em [`./internal/server`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/server) e são utilizados para registrar as rotas da API referentes a cada recurso do sistema, estes arquivos por sua vez referenciam o controller e as funções que receberão a requisição em [`./internal/api/controller`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/controller);

    - [`./internal/api/middleware`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/middleware): Os arquivos deste diretório são importados em [`./internal/api/route`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/route) e são utilizados como um intermediário para validações entre o roteamento e o controller http. Exemplo, recursos protegidos da API que precisam de autenticação utilizam o [`auth_middleware`](https://github.com/scienceandcode/habits-todo-backend/blob/staging/internal/api/middleware/auth_middleware.go) que tem sua função chamada para validar as credenciais do usuário antes de enviar para o controller processar a request. Caso o usuário esteja inválido, é retornado erro e a requisição não é processada.

    - [`./internal/api/controller`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/controller): Controladores HTTP, responsável por receber as requisições com seus caminhos registrados no diretório de rotas, enviar as informações para processamento da lógica de negócio nos arquivos presentes em [`./internal/api/service`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/service) e devolver as respostas HTTP ao cliente API;

    - [`./internal/api/dto`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/dto): Contemplam as estruturas de dados que são enviados nas requisições pelo cliente HTTP, bem como as estruturas de respostas que são devolvidas através da API também. Estes DTOs são utilizados nos [controllers](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/controller) passando os parâmetros da request, para que estes parâmetros tenham tipos bem definidos nas demais camadas do sistema (services e camadas de comunicação com o banco de dados). DTOs de resposta também são retornados dos services, para que os controllers os devolvam estruturados para o cliente HTTP da API.

    - [`./internal/api/service`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/service): Implementações de arquivos com as regras de negócio e casos de uso da aplicação, recebendo informações de controllers (ou outros services) para realizar processamentos de dados e obtenções / envio dos dados para o banco de dados utilizando a camada [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/repository). Esta camada também é responsável por realizar validações e retornar erros quando necessário.

    - [`./internal/api/errors`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/api/errors): Contempla as estruturas padrão de erros utilizada para respostas da API, estes são usados pelos services que ao retornar para o controller irão devolver como resposta de erro para o cliente da API.


  - [`./internal/db`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/db): Arquivos que estabelecem conexão com o banco de dados na inicialização da aplicação. A conexão é posteriormente usada nos arquivos implementados em [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/repository);

  - [`./internal/model`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/model): Representação das entidades de persistência da aplicação (utilizando o [GORM](https://gorm.io)). Cada model representa uma tabela do banco de dados;

  - [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/repository): Arquivos de comunicação com o banco de dados através das entidades presentes em [`./internal/model`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/model);

  - [`./internal/server`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal/server): Diretório com os arquivos relativos à configuração ao startar aplicação, com o início do servidor HTTP e configuração do handler de execução do projeto (AWS Lambda ou GIN local). Também existe o pacote de injeção de dependência do projeto, que utiliza o [wire](https://github.com/google/wire).

- [`./pkg`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/pkg): Diretório com arquivos e implementações reutilizáveis, que podem ser livremente importados para as demais camadas do projeto. Os arquivos desse diretório são passíveis de serem compartilhadas com contextos externos ao projeto. Portanto, nenhuma implementação nesse diretório pode depender de arquivos presentes em [`./internal`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/internal).

  - [`./pkg/common`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/pkg/common): Funções e helpers comuns que podem ser reutilizados em qualquer camada do projeto.

  - [`./pkg/integration`](https://github.com/scienceandcode/habits-todo-backend/tree/staging/pkg/integration): Representação de estruturas referentes a sistemas externos que eventualmente são utilizados dentro do contexto desse projeto. EX: Estruturas de dados retornadas por APIs terceiras (Google, Notion, etc).

### Arquitetura

Levando em consideração a estrutura de [diretórios](#diretórios) da aplicação, todo arquivo com código `.go` no início de sua declaração possui um `package` baseado no diretório, para dar contexto referente às responsabilidades de implementação da estrutura e funções presentes no arquivo. 
O diagrama abaixo demonstra a arquitetura e a interação entre os componentes no projeto e referencia em cada contexto a qual package os componentes se referem:

![image](https://github.com/user-attachments/assets/5a83505a-b8e1-472c-bb8e-bb81267ef82b)

## Fluxos de autenticação e autorização

### Google

#### Diagrama de autenticação e autorização 

Com o intuito de poder realizar integrações com o google agenda via API e obter informações como e-mail, foto de perfil e informações básicas para a integração com o HabisTodo, foi realizado um fluxo de autorização com o google, diagramado a seguir:

![google-authorization](https://github.com/user-attachments/assets/800d61bf-6f6b-4b6a-9116-6b57f3c9c9f4)

#### Configurando a integração google para testes locais

Caso você deseje permitir o funcionamento da integração com o google localmente, você precisará criar um projeto através do [console do google cloud](https://console.cloud.google.com).

Com o login realizado e o google cloud console aberto, clique em "Selecione um projeto" ou caso um projeto já esteja selecionado, clique no botão para trocar/ criar um projeto novo:

![image](https://github.com/user-attachments/assets/c17a7ff8-2568-4d0a-961a-09447ce10a6b)

Com a modal de projetos aberta, clique em "Novo projeto". Em seguida, preencha o nome do projeto (HabitsTodo), selecione uma organização (opcional), e clique em Criar.

![image](https://github.com/user-attachments/assets/ecbc7cd5-7e89-4d51-a599-484570d9e8e2)

![image](https://github.com/user-attachments/assets/d8176de9-ac7b-4566-a04a-59bdeffcd609)

Com o projeto criado, o google voltará para a tela inicial, você poderá selecionar o projeto criado pela notificação (exemplo na imagem abaixo), ou clicando em "Selecione um projeto" (mesmo botão demonstrado no passo 1): 

![image](https://github.com/user-attachments/assets/c6814fb3-73ee-4e12-986a-3771d15a4ff7)

Com o projeto selcionado, a tela abaixo com o menu lateral deve aparecer (projeto já estará selecionado no topo da página):

![image](https://github.com/user-attachments/assets/b169ca21-d2fc-4fe6-8e02-121518bc307f)

Iremos ativar o serviço do google agenda no projeto para que o aplicativo HabitsTodo consiga pedir ao usuário acesso à agenda. Para isso navegaremos até "APIs e Serviços" e selecionaremos "APIs e serviços ativados":

![image](https://github.com/user-attachments/assets/f6185ac5-2596-4af8-a9b4-b26f527d81fa)

Na tela de APIs e serviços ativados clicaremos em "Ativar APIs e serviços":

![image](https://github.com/user-attachments/assets/6c047d6b-d1b4-40d2-ae74-579703498711)

Na tela de APIS e serviços buscaremos pelo calendar e realizaremos a busca:

![image](https://github.com/user-attachments/assets/43ed733b-8aa6-4ea0-b0be-3388ac7c4461)

Selecionaremos o Google Calendar API para ativar no projeto, e posteriormente clicaremos em "Ativar":

![image](https://github.com/user-attachments/assets/4be43160-a6bf-4a08-9019-5e286a737cf0)

![image](https://github.com/user-attachments/assets/a1967bfb-7549-4356-833e-0074b06ba790)

Após ativar o google calendar, agora podemos clicar no menu "Credenciais", pois iremos realizar criação do cliente OAuth para poder realizar o fluxo de autorização e obter um token através do HabitsTodo.

![image](https://github.com/user-attachments/assets/d6d3000c-1448-40d3-976d-95dd260f2f04)

Ao abrir a tela de credenciais, será solicitada a configuração da tela de consentimento antes de ser possível criar o cliente.

![image](https://github.com/user-attachments/assets/16a08cd0-41c7-4eba-8433-f453de3f1632)

Clique em "Vamos começar" para prosseguir com a configuração:

![image](https://github.com/user-attachments/assets/43925267-65d5-4532-9bc3-25d4bd4abac4)

No primeiro passo, preencha "HabitsTodo" no nome do app, e selecione o seu email:

![image](https://github.com/user-attachments/assets/5c0f8c45-7f04-4db0-9574-018d72d1ab2b)

> Após preencher os dados, siga para o próximo passo.

Selecione a opção de público externo e siga para o próximo passo:

![image](https://github.com/user-attachments/assets/7e494062-6263-4a72-87c1-46552f0d6175)

> OBS: Caso sua conta google seja corporativa, será possível selecionar o público interno para o aplicativo e não será necessário adicionar e-mails de teste para integrar com o projeto localmente

Preencha os dados de contato da sua conta google (preferencialmente o mesmo email que você está utilizando), e siga para o próxomo passo.

![image](https://github.com/user-attachments/assets/9da692db-3a33-4e30-9bd4-c1fd43be9ab1)

Concorde com os termos google e prossiga. Ao concluir essa etapa, clique em "Criar" para concluir o processo.

![image](https://github.com/user-attachments/assets/8c204857-4145-41e1-965e-e1d62edcd2bb)

Na tela "Visão Geral de OAuth" aberta em seguida, podemos voltar para o processo de criar as credenciais do aplicativo que integrará localmente no projeto. Seguiremos para "Clientes":

![image](https://github.com/user-attachments/assets/b1822ce3-e609-4ad1-8fb4-2974bb6b55c3)

Podemos então clicar em "Criar cliente":

![image](https://github.com/user-attachments/assets/91b300e7-cdd6-4065-ae37-2b535745cd7f)

Selecione o tipo de aplicativo como "Aplicativo da Web":

![image](https://github.com/user-attachments/assets/807ba2c9-2a10-4717-aec3-5237e60e3ceb)

Preencha os campos de nome do cliente OAuth (HabitsTodo) e URL de redirecionamento da Aplicação (deve ser `http://localhost:[porta]/api/google/auth/code`).

**Atenção: a porta informada deve ser a mesma que está configurada em seu HTTP_SERVER_PORT no arquivo .env do projeto**

![image](https://github.com/user-attachments/assets/2ed16eb8-f1a6-432d-99a0-b25b98774f5f)

Após clicar em criar, será retornado para a listagem de clientes oauth. Podemos então clicar no client oauth recém criado.

![image](https://github.com/user-attachments/assets/20fdc315-d43d-4f93-8a23-b3d3c59ae239)

Com a tela do cliente OAuth aberto, teremos acesso à informação do id de cliente e chave secreta:

![image](https://github.com/user-attachments/assets/70e6b54f-36ce-418d-b870-d64c5bc0bfd0)

Atualizaremos agora as variáveis de ambiente no arquivo `.env` relativas à autenticação google:

![image](https://github.com/user-attachments/assets/b071e1f6-538c-43fc-bd34-b321b656445b)

- Na variável `GOOGLE_CLOUD_CLIENT_ID` informaremos o valor copiado do ID do cliente demonstrado no passo anterior.
- Na variável `GOOGLE_CLOUD_CLIENT_SECRET` informaremos o valor copiado a chave secreta do client também demonstrada no passo anterior.
- Na variável `GOOGLE_CLOUD_REDIRECT_URI` é necessário informar a mesma URL de redirecionamento que informamos ao cadastrar o cliente OAuth.
- Na variável `GOOGLE_CLOUD_AUTH_STATE_SECRET_KEY` é necessário informar um valor/ chave secreta de sua livre escolha, este deve ser um valor aleatório conhecido apenas na sua máquina local. O state é usado para gerar o link de autorização e é validado ao tentar gerar um token no google, desta forma garantimos que o fluxo de autorização iniciou sempre pelo HabitsTodo e de algum local externo.

Após configurar as variáveis, iremos permitir a autorização do aplicativo de teste para a sua conta google.

Voltando para o seu google cloud console, clique em "Público-alvo" para adicionar seu e-mail como e-mail de teste e permitir a autorização da aplicação em sua conta google.

![image](https://github.com/user-attachments/assets/54b9798c-f0bb-4e72-90db-de125a9ead4d)

Informe seu e-mail google (preferencialmente o mesmo logado no google cloud console) e clique em salvar.

![image](https://github.com/user-attachments/assets/d3eef7ac-78a1-4e30-bb49-3511b7e8f64f)

Após esta configuração, você poderá fechar seu google cloud console, e executar o HabitsTodo localmente. Lembrando que deve ser executado na mesma porta que foi configurado na URL de redirecionamento cadastrada no cliente OAuth.

Com a aplicação rodando, navegue até `http://localhost:[porta]/api/google/auth/setup`.

Faça login com a conta google ou selecione a conta existente, lembrando que deve ser a mesma conta que você cadastrou como usuário de teste para o aplicativo.

![image](https://github.com/user-attachments/assets/1ffe87d8-5e41-4660-8608-a131cf04dd06)

Como o aplicativo ainda é não verificado, aparecerá a mensagem de não verificação do google, poderemos clicar em continuar:

![image](https://github.com/user-attachments/assets/39a04cd3-b227-4dc0-8918-f0d3bad990ec)

Caso as informações de clientID e secret configuradas no projeto estejam corretas, o google identificará o aplicativo HabitsTodo, seguiremos na opção "Continuar"

![image](https://github.com/user-attachments/assets/5d1c9561-d941-4351-bb82-d6fbac500ece)

Permitiremos o escopo de agenda (no checkbox) e clicaremos em continuar.

**Importante: Caso não seja selecionado o escopo da agenda, a aplicação retornará um erro e irá solicitar que o aplicativo seja autorizado novamente. Desta forma, será necessário iniciar novamente o passo à passo de autorização acessando `http://localhost/api/google/auth/setup`**

![image](https://github.com/user-attachments/assets/c3cbc725-9d01-4460-bdda-6660ae3a647f)
  
Com a autorização concluída, o google irá redirecionar para o HabitsTodo novamente e a mensagem de sucesso abaixo será exibida no navegador:

![image](https://github.com/user-attachments/assets/9406dd05-a42c-4dc4-9d9f-a1e0209de87d)

Após a conclusão desta etapa, a autenticação/ autorização está concluída e a aba poderá ser fechada.

OBS: Caso em algum momento do processo ocorram erros, estes serão retornados também na URL de redirecionamento, analise as mensagens indicando os erros, realize as devidas correções e recomece o processo pela URL `http://localhost:[porta]/api/google/auth/setup` até que o processo seja bem sucedido.

> É possível também consultar na tabela `google_o_auth_tokens` do seu banco de dados o token google persistido, garantindo que o processo foi concluído.

> A partir da autenticação/ autorização com google, os locais do sistema que integram com google agenda para criar eventos vinculados ao hábito do usuário irá criar os eventos e manipulá-los quando os hábitos e eventos pertencerem ao usuário com mesmo e-mail que autorizou a conta google no HabitsTodo.

## Logs da aplicação

...

## Contribuindo com o projeto

### Fluxo de trabalho

### Pull requests
