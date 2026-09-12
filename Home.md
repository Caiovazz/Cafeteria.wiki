Bem vindo a Cafeteria Wiki!!

# Descrição✏️

O projeto Cafeteria foi desenvolvido com foco na apresentação e organização do layout da página Café.

Entre as principais funcionalidades estão:

Organização das informações da cafeteria;
Estrutura preparada para futuras melhorias;
Integração contínua em prática.

# Objetivo🎯

Nossa empresa CodeFactory Solutions  foi responsável pela manutenção  e desenvolvimento do layout do site da Cafeteria CodeFactory.


Entretanto,antes da implementação da solução, a equipe enfrentava dificuldades relacionadas à falta de padronização do ambiente de desenvolvimento. Isso poderia ocasionar conflitos entre códigos e tornar o processo de atualização e publicação do site mais demorado,então,
para solucionar tal problema foi instaurada uma estrutura de desenvolvimento utilizando práticas da Integração Contínua.

# Estrutura do Projeto🏗️

Organização do projeto em um repositório no GitHub;
Utilização do Docker para criar o ambiente da aplicação;
Utilização do Nginx como servidor web;
Automação de testes através do GitHub Actions;
Aplicação de práticas de Integração Contínua.

# Tecnologias Utilizadas🛠️

- HTML e CSS: Utilizada para construção , organização e estilo do site;

- Git: Gerenciamento do versionamento do código;

- GitHub: Armazenamento do projeto e colaboração  em equipe;

- Docker: Criação e execução do ambiente  da aplicação;

- Nginx: Responsável por disponibilizar a aplicação web;

- GitHub Actions: Automação das etapas do pipeline de CI/CD.

# Fluxo de Braches⚡ (main , desenvolvimento  e feature/*)

## Main

 A branch main representa a versão principal e estável do projeto.É nela que fica o código considerado pronto para ser utilizado ou 
 publicado.Entretanto,alterações não devem ser feitas diretamente na main.As atualizações chegam por meio de Pull Requests, após passarem pelas etapas de desenvolvimento e validação.

## Desenvolvimento

A branch desenvolvimento é utilizada para reunir e testar as alterações desenvolvidas pela equipe antes que elas sejam enviadas para a main.
Ela funciona como uma etapa intermediária entre o desenvolvimento das funcionalidades e a versão principal do projeto.

OBS❗ Em nosso projeto colocamos a feature/* dentro da branche desenvolvimento,e depois colocamos dentro da main.

## Feature/*

As branches feature/* são criadas para desenvolver uma nova funcionalidade ou alteração específica do projeto.Depois que a funcionalidade estiver concluída, ela é enviada para a branch desenvolvimento por meio de um Pull Request.

# Processo de Pull Request e Merge⚙️

O Pull Request é utilizado para enviar uma alteração desenvolvida em uma branch feature/* para revisão antes de entrar no projeto.

O Merge é o processo de juntar as alterações de uma branch dentro de outra.

Exemplicando melhor, pense que eu criei uma nova feature/* , mas ela ainda não está incluída na branch desenvolvimento, depois que o Pull Request é analisado e aprovado, a Merge é realizada.Isso significa que a feature/* criada está dentro da branch desenvolvimento. 

# Pipeline do GitHub Actions⚙️

O GitHub Actions é uma ferramenta do GitHub utilizada para automatizar tarefas do projeto.Realizando automações da verificação definidas no projeto.

## O que é a Pipiline?

Quando um integrante desenvolve uma alteração em uma branch feature/* e envia o código para o GitHub, o GitHub Actions pode iniciar automaticamente a pipeline configurada no projeto.

- As configurações do GitHub Actions ficam dentro do diretório:

.github/workflows/

- Nesse diretório ficam os arquivos responsáveis por definir quando a pipeline será executada e quais tarefas deverão ser realizadas.


# Instalação e Execução ⚙️

## Antes de iniciar, é necessário ter instalado no computador:

Git;
Docker;
Docker Compose.

Primeiro, faça o download do projeto utilizando o Git:

git clone url_do_projeto ,depois entre na pasta do projeto cd nome_do_projeto;

## Acessar a branch Desenvolvimento

Para trabalhar com a versão de desenvolvimento: git checkout desenvolvimento e par atualizar a brach com a versão mais recente: git pull origin desenvolvimento.

## Construção do Container

Como a aplicação utiliza Docker e Nginx, o projeto pode ser executado dentro de um container.

- Dentro do Docker será criada uma imagem contendo a aplicação e o ambiente necessário para sua execução;

-Depois de criar a imagem,o container ficará responsável por executar o servidor Nginx e disponibilizar a página web.

## Acesso ao Projeto

Com o container em execução, abra o navegador e acesse.

- A página da Cafeteria deverá ser apresentada.

# Informações adicionais sobre os integrantes da equipe👥

Letícia Maria👤
Responsabilidades: 

Execução  do Git Actions;
Utilização  do Github  e Git para controle de versionamento;
Realização  de Pull Request e Merge;
Integração  das alterações;
Realização  do Git Wiki.

Caio Vaz👤
Responsabilidades:
Utilização  do Github e Git para controle de versionamento;
Realização  de Pull Request e Merge;
Integração  das alterações;
Construção do Docker;
Construção  da Página Weeb.







































