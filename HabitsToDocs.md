
Esta página contempla a documentação técnica do projeto HabitsTodo, considerando algumas estruturas, decisões e fluxos importantes da aplicação.

## Conteúdos

- [Estrutura do projeto](#estrutura-do-projeto)
  - [Diretórios](#diretórios)
  - [Arquitetura](#arquitetura)
- [Fluxos de autenticação](#fluxos-de-autenticação)
- [Logs da aplicação](#logs-da-aplicação)
- [Contribuindo com o projeto](#contribuindo-com-o-projeto)
  - [Fluxo de trabalho](#fluxo-de-trabalho)
  - [Pull requests](#pull-requests)

## Estrutura do projeto

### Diretórios

As pastas referentes aos pacotes e implementações do projeto estão descritas a seguir, considerando-as a partir da raiz do repositório:

- [`./cmd/habits-todo-backend/main.go`](https://github.com/scienceandcode/habits-todo-backend/tree/main/cmd/habits-todo-backend): Diretório com o arquivo base de execução do projeto, sendo o ponto de entrada para inicializar a API HabitsTodo. O HabitsTodo é um projeto **_API First_**, ou seja, todas as funcionalidades do projeto possuem como ponto de entrada um *endpoint* da API;

- [`./internal`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal): Implementações internas e definições relativas à API e domínio do projeto. As implementações presentes nesse diretório se limitam apenas ao projeto habits-todo-backend e nunca são expostos para outros contextos;

  - [`./internal/api`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api): Implementação dos componentes de API (Controladores, rotas, services e parsers de request ou response);

    - [`./internal/api/route`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api/route): Os arquivos deste diretório são importados em [`./internal/server`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/server) e são utilizados para registrar as rotas da API referentes a cada recurso do sistema, estes arquivos por sua vez referenciam o controller e as funções que receberão a requisição em [`./internal/api/controller`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api/controller);

    - [`./internal/api/controller`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api/controller): Controladores HTTP, responsável por receber as requisições com seus caminhos registrados no diretório de rotas, enviar as informações para processamento da lógica de negócio nos arquivos presentes em [`./internal/api/service`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api/service) e devolver as respostas HTTP ao cliente API;

    - [`./internal/api/service`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/api/service): Implementações de arquivos com as regras de negócio e casos de uso da aplicação, recebendo informações de controllers (ou outros services) para realizar processamentos de dados e obtenções / envio dos dados para o banco de dados utilizando a camada [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/repository). Esta camada também é responsável por realizar validações e retornar erros quando necessário.

  - [`./internal/db`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/db): Arquivos que estabelecem conexão com o banco de dados na inicialização da aplicação. A conexão é posteriormente usada nos arquivos implementados em [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/repository);

  - [`./internal/model`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/model): Representação das entidades de persistência da aplicação (utilizando o [GORM](https://gorm.io)). Cada model representa uma tabela do banco de dados;

  - [`./internal/repository`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/repository): Arquivos de comunicação com o banco de dados através das entidades presentes em [`./internal/model`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/model);

  - [`./internal/server`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal/server): Diretório com os arquivos relativos à configuração ao startar aplicação, com o início do servidor HTTP e configuração do handler de execução do projeto (AWS Lambda ou GIN local).

- [`./pkg`](https://github.com/scienceandcode/habits-todo-backend/tree/main/pkg): Diretório com arquivos e implementações reutilizáveis, que podem ser livremente importados para as demais camadas do projeto. Os arquivos desse diretório são passíveis de serem compartilhadas com contextos externos ao projeto. Portanto, nenhuma implementação nesse diretório pode depender de arquivos presentes em [`./internal`](https://github.com/scienceandcode/habits-todo-backend/tree/main/internal).

  - [`./pkg/common`](https://github.com/scienceandcode/habits-todo-backend/tree/main/pkg/common): Funções e helpers comuns que podem ser reutilizados em qualquer camada do projeto.

  - [`./pkg/integration`](https://github.com/scienceandcode/habits-todo-backend/tree/main/pkg/integration): Representação de estruturas referentes a sistemas externos que eventualmente são utilizados dentro do contexto desse projeto. EX: Estruturas de dados retornadas por APIs terceiras (Google, Notion, etc).

### Arquitetura

Levando em consideração a estrutura de [diretórios](#diretórios) da aplicação, todo arquivo com código `.go` no início de sua declaração possui um `package` baseado no diretório, para dar contexto referente às responsabilidades de implementação da estrutura e funções presentes no arquivo. 
O diagrama abaixo demonstra a arquitetura e a interação entre os componentes no projeto e referencia em cada contexto a qual package os componentes se referem:

![image](https://github.com/user-attachments/assets/5a83505a-b8e1-472c-bb8e-bb81267ef82b)



## Fluxos de autenticação

...

## Logs da aplicação

...

## Contribuindo com o projeto

### Fluxo de trabalho

### Pull requests
