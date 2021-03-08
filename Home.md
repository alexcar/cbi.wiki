# Cadastro Base do Internauta - CBI

## Objetivo
O Cadastro Base do Internauta - CBI é um projeto open source e tem como objetivo cadastrar e administrar as informações dos internautas para ser utilizado em qualquer área de negócio. <br />
O CBI está dividido em duas áreas. A primeira área é o cadastro propriamente dito onde o internauta pode cadastrar ou alterar, mediante identificação, seus dados pessoais. A segunda área, que é privada, destina-se ao administrador gerenciar as informações dos internautas.

## Quem pode usar
O CBI é um projeto open source e pode ser usado como uma fonte de estudos, bem como de forma parcial ou total em projetos open source ou comercial.

## Arquitetura e Tecnologias
O CBI utiliza uma arquitetura em camadas possibilitando a flexibilidade na implementação de novas tecnologias, tornando assim o ciclo de vida de desenvolvimento mais produtivo.

### Camada Interface do Usuário
A Camada Interface do Usuário tem como objetivo disponibilizar uma interface gráfica em HTML para que os usuários possam interagir com o CBI.<br />
O Angular versão 11.1.0 é a tecnologia usada para gerar as páginas web utilizando o Typescript como linguagem de programação.

### Camada API RESTful
A Camada API RESTful tem como objetivo trocar informações com a Camada Interface do Usuário, bem como interagir com outras APIs RESTful externas ao contexto do CBI.<br />
De uma forma resumida, uma API RESTful baseia-se em requisições HTTP para obter, inserir, alterar e excluir dados em XML, JSON e entre outros formatos.<br />
O Web API .NET 5 da Microsoft é a tecnologia usada no desenvolvimento da API RESTful com a linguagem de programação C# versão 9.

### Camada de Serviço
A Camada de Serviço tem como objetivo a orquestração das solicitações provenientes da Camada API RESTful quando se deseja modificar o estado de uma informação.<br />
Entenda por modificar o estado de uma informação quando se deseja incluir, alterar ou excluir uma informação.
De forma resumida, a Camada de Serviço ora solicita a Camada de Domínio a processar regras de negócio, ora ordena a Camada de Dados a ler e/ou persistir os dados no banco de dados.<br />
O C# na versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Serviço.

### Camada de Domínio
A Camada de Domínio tem como objetivo processar as regras de negócio de forma a poder validar a integridade das informações.<br />
A Camada de Domínio não deve ter nenhum acoplamento com as demais camadas, sendo suficientemente capaz de processar as regras de negócio independentemente da origem da informação. Ou seja, não importa se uma informação veio da Camada de Serviço proveniente da Camada API RESTful ou se foi recuperada do banco de dados.<br />
O C# na versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Domínio.

### Camada de Dados
A Camada de Dados tem como objetivo gerenciar o armazenamento das informações em um banco de dados.<br />
Ora a Camada API RESTful ordena a Camada de Dados a recuperar informações para serem visualizadas na Interface do Usuário, ora a Camada de Serviço ordena a Camada de Dados a modificar o estado das informações resultante do processamento das regras de negócio pela Camada de Domínio.<br />
O banco de dados utilizado é o SQL Server 2019.<br />
O EF (Entity Framework) Core 5 é usado para servir como um mapeador relacional de objeto (O/RM) e o C# na versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Dados.
