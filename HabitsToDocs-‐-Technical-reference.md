
Esta página contempla a documentação técnica do projeto HabitsTodo, considerando algumas estruturas, decisões e fluxos importantes da aplicação.

## Conteúdos

- [Estrutura do projeto](#estrutura-do-projeto)
  - [Diretórios](#diretórios)
  - [Arquitetura](#arquitetura)
- [Fluxos de autenticação e autorização](#fluxos-de-autenticação-e-autorização)
  - [Google](#google)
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

Com o intuito de poder realizar integrações com o google agenda via API e obter informações como e-mail, foto de perfil e informações básicas para a integração com o HabisTodo. Foi realizado um fluxo de autorização com o google, diagramado a seguir:

![google-authorization](https://github.com/user-attachments/assets/800d61bf-6f6b-4b6a-9116-6b57f3c9c9f4)

#### Configurando a integração google para testes locais

Caso você deseje permitir o funcionamento da integração com o google localmente, você precisará criar um projeto através do [console do google cloud](https://console.cloud.google.com).

1 - Com o login realizado e o google cloud console aberto, clique em "Selecione um projeto":
![image](https://github.com/user-attachments/assets/c17a7ff8-2568-4d0a-961a-09447ce10a6b)

2 - Com a modal de projetos aberta, clique em "Novo projeto". Em seguida, preencha o nome do projeto (HabitsTodo), selecione uma organização (opcional), e clique em Criar.

![image](https://github.com/user-attachments/assets/ecbc7cd5-7e89-4d51-a599-484570d9e8e2)

![image](https://github.com/user-attachments/assets/d8176de9-ac7b-4566-a04a-59bdeffcd609)

3 - Com o projeto criado, o google voltará para a tela inicial, você poderá selecionar o projeto criado pela notificação (exemplo na imagem abaixo), ou clicando em "Selecione um projeto" (mesmo botão demonstrado no passo 1): 

![image](https://github.com/user-attachments/assets/c6814fb3-73ee-4e12-986a-3771d15a4ff7)

4 - Com o projeto selcionado, a tela abaixo deve aparecer (projeto selecionado no topo da página):




## Logs da aplicação

...

## Contribuindo com o projeto

### Fluxo de trabalho

### Pull requests
