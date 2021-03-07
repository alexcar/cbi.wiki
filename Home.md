# Cadastro Base do Internauta - CBI

## Objetivo
O cadastro Base do Internauta - CBI tem como objetivo administrar informações de internautas para ser utilizado e/ou adaptado em qualquer área de negócio.<br />
O CBI está dividido em duas áreas. A primeira é uma área pública onde o usuário pessoa física ou jurídica deve preencher um formulário para cadastrar suas informações. A segunda é a área privada onde destina-se ao usuário com perfil de admnistrador gerenciar os cadastros dos internautas.

## Quem pode usar
O CBI pode ser usado como uma fonte de estudos para os estudantes de programação web, bem como pode ser usado sem qualquer restrição de forma total ou parcial em projetos open source ou comercial.

## Arquitetura e Tecnologias
O CBI utiliza uma arquitetura em camadas de forma a poder implementar as boas práticas de desenvolvimento, tornando assim o ciclo de vida de desenvolvimento mais produtivo, mitigando os erros e flexibilizando à implementação de novas tecnologias.

### Camada Interface do Usuário
A camada Interface do Usuário tem como objetivo disponibilizar ao usuário do CBI páginas web para poder gerenciar as informações.<br />
O Angular versão 11.1.0 é a tecnologia usada para gerar as páginas web utilizando o Typescript como linguagem de programação. 

### Camada API RESTful
A camada API RESTful tem como objetivo trocar informações com a camada Interface do Usuário, bem como interagir com outras APIs externas ao contexto do CBI.<br />
De uma forma bem resumida, uma API RESTful basea-se em requisições HTTP para obter, inserir, alterar e excluir dados em XML, JSON e entre outros formatos.<br />
O Web API .NET 5 da Microsoft é a tecnologia usada no desenvolvimento da API RESTful com a linguagem de programação C# versão 9.

### Camada de Serviço
A camada de Serviço tem como objetivo a orquestração das solicitações provenientes da camada API quando se deseja modificar o estado de uma informação.<br />
Entenda por _modificar o estado_ quando se deseja incluir, alterar ou excluir uma informação.<br />
De forma resumida, a Camada de Serviço ora ordena a Camada de Domínio processar regras de negócios, ora ordena a Camada de Dados a ler e/ou persistir os dados no banco de dados.<br />
O C# versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Serviço.

### Camada de Domínio
A Camada de Domínio tem como objetivo processar as regras de negócios de forma a validar a integridade das informações.<br />
A Camada de Domínio não deve ter nenhum acoplamento com as demais camadas, sendo suficientemente capaz de processar as regras de negócios independentemente da origem da informação. Ou seja, não importa se uma informação veio da Camada de Serviço proveniente da Camada API ou se foi recuperada do banco de dados.<br />
O C# versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Domínio.

### Camada de Dados
A camada de Dados tem como objetivo gerenciar o armazenamento das informações em um banco de dados.<br />
Ora a Camada API ordena a Camada de Dados para recuperar informações, ora a Camada de Serviço ordena a Camada de Dados para modificar o estado das informações.<br />
O banco de dados utilizado é o SQL Server 2019.<br />
O EF (Entity Framework) Core 5 é usado para servir como um mapeador relacional de objeto (O/RM) e o C# versão 9 é a linguagem de programação usada no desenvolvimento da Camada de Dados.

## Como contribuir para o projeto
Para contribuir para o projeto, leia o arquivo [README](https://github.com/alexcar/CadastroBase/) para obter mais informações.

