## 4.1. Projeto Arquitetural

A arquitetura do sistema segue o padrão 3-Tier (Três Camadas), que é uma implementação comum do padrão Model-View-Controller (MVC) em aplicações web.

•	Camada de Apresentação (View): Composta pelos arquivos Handlebars (.hbs) e HTML, responsáveis por renderizar a interface com a qual o usuário interage.

•	Camada de Aplicação/Lógica (Controller): Implementada com Express.js. Esta camada recebe as requisições HTTP do cliente, processa a lógica de negócio e coordena a interação entre a View e o Model.

•	Camada de Dados (Model): Responsável pela comunicação com o banco de dados MySQL. Contém a lógica para acessar, inserir, atualizar e deletar os dados das tarefas e usuários.

4.2. Projeto de Componentes

O sistema é modularizado nos seguintes componentes principais:

•	Frontend (Views): Contém os templates Handlebars para cada página (login.hbs, register.hbs, tasks.hbs).

•	Backend (Servidor Express):

	Routes: Define as rotas da API (ex: GET /tasks, POST /tasks).

	Controllers: Processam as requisições, chamam os serviços e enviam as respostas (ex: taskController.js).

	Models: Representam as tabelas do banco de dados (User, Task) e contêm os métodos para interagir com elas.

4.3. Propriedades e Princípios de Projeto

Durante o desenvolvimento, foram aplicados os seguintes princípios de projeto:

•	Separação de Responsabilidades (Separation of Concerns): A arquitetura MVC é um exemplo claro deste princípio. O código relacionado à interface (View), à lógica de negócio (Controller) e ao acesso a dados (Model) está em componentes distintos, facilitando a manutenção e a evolução do sistema.

•	Orientação a Objetos: O backend foi estruturado utilizando classes para representar as entidades do sistema, como Task e User. Isso promove o encapsulamento e a reutilização de código.

