# DOCUMENTO DE CASOS DE USOS
## Tema: Gerência de Projetos| Grupo: GitHub
### Aluno responsável: Thiago Ribeiro Pereira


## 1. Introdução

Nesse documento é exibido as principais funcionalidades relacionadas a gerência de projetos (Project management) do GitHub, exibido em especial através de um Diagrama de Casos de Uso e suas Especificações.

## 2. Identificação dos atores
| Ator   |      Nome do Ator      |  Descrição Ator |
|--------|:----------------------:|:----------------:|
| Ator 01 |  Colaborador | Uma pessoa que está envolvida em alguma organização e que possa ler, escrever ou ter permissões de administrador para um ou mais repositórios na sua organização. |


## 3. Identificação dos Casos de Uso
| #UC   |      Nome UC      |  Descrição UC |
|--------|:----------------------:|:----------------:|
| UC-01 |  Criar Issue | Uma ferramenta que armazena componentes que auxilia a rastrear idéias, aprimoramentos, tarefa ou erros para o projeto Github. |
| UC-02 |  Criar Project Board | Uma plataforma que exibe todo o trabalho da equipe. |
| UC-03 |  Criar Label | Uma característica ou tipo de uma Issue  |
| UC-04 | Criar Milestone | Componente que informará sobre o projeto como um todo  |
| UC-05 | Criar Assign | A atribuição de responsabilidades. |
| UC-06 | Criar Coluna | Um componentes que armazena outros componentes em uma Project Board  |
| UC-07 | Adicionar Card | Um cartão que conterá informações de atividades feitas ou a ser feitas|
| UC-08 | Filtrar Card | Uma opção de selecionar o tipo de card que o usuário deseja visualizar|

## 4. Diagrama de Caso de Uso

<a href="http://pt-br.tinypic.com?ref=35it4ll" target="_blank"><img src="http://i68.tinypic.com/35it4ll.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

## 5. Especificação dos Casos de Uso

### UC-01 Criar Issue

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborar deve estar logado em sua conta

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Issues”.
1. O usuário clica em "New issue"
1. O usuário digita um Título.
1. O usuário clica em "Submit new issue"
1. O caso de uso é encerrado.

#### Fluxos de Exceção (FE)

**Botão "Submit new issue" bloqueado porque campo Titulo esta em branco na criação de uma issue**

1. Esse fluxo é chamado no passo 5 do FP.
1. O caso de uso retorna ao fluxo de origem.


#### Pós-condições
*  Uma issue é criada e fica disponível para ser ultilizada .

### UC-02 Criar Project Board

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborador deve estar logado em sua conta
1. Colaborador deve estar em um projeto e ter permissão para alterar o projeto. 

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Projects”.
1. O usuário clica em "New Project".
1. O usuário digita um nome e uma descrição.
1. O usuário clica em "Save project".
1. O caso de uso é encerrado.

#### Fluxos de Exceção (FE)

**Campo nome obrigatório em branco na criação de uma Project Board**
1. Esse fluxo é chamado no passo 3 do FP.    
1. O usuário clica em “Save Label”.
1. O sistema apresenta uma mensagem de erro : “can't be blank”.
1. O caso de uso retorna ao fluxo de origem.


#### Pós-condições
*  Uma Project Board é criada e fica disponível para ser ultilizada na lista de Projects.


### UC-03 Criar Label

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborar deve estar logado em sua conta

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.    
1. O usuário clica em “Issues”.    
1. O usuário clica em “Labels”.
1. O usuário clica em "New Label"
1. O usuário digita um nome para a label.
1. O usuário seleciona uma quadrado de cor para representar a label.
1. O usuário clica em "Create Label"
1. O caso de uso é encerrado.    

#### Fluxos de Exceção (FE)

**Campo nome obrigatório em branco na criação de uma label**
1. Esse fluxo é chamado no passo 4 do FP.    
1. O usuário clica em “ Create Label”
1. O sistema apresenta uma mensagem de erro : “Name can't be blank”.
1. O caso de uso retorna ao fluxo de origem.


#### Pós-condições
*  Uma label é criada e fica disponível para ser ultilizada na lista de Labels 

### UC-04 Criar Milestone

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborador deve estar logado em sua conta
1. Colaborador deve estar em um projeto e ter permissão para alterar o projeto. 

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Issues”.
1. O usuário clica em "Milestones".
1. O usuário digita um nome e uma descrição.
1. O usuário clica em "Create milestone".
1. O caso de uso é encerrado.

#### Fluxo Alternativo (FA)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Pull requests”.
1. O usuário clica em "Milestones".
1. O usuário digita um nome e uma descrição.
1. O usuário clica em "Create milestone".
1. O caso de uso é encerrado.

#### Fluxos de Exceção (FE)

**Campo titulo obrigatório em branco na criação de uma Project Board**
1. Esse fluxo é chamado no passo 3 do FP.    
1. O usuário clica em “Create milestone”.
1. O sistema apresenta uma mensagem de erro : “Title can't be blank”.
1. O caso de uso retorna ao fluxo de origem.


#### Pós-condições
*  Um milestone é criado e fica disponível para ser utilizado na lista de milestones.

### UC-05 Criar Assign

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborador deve estar logado em sua conta
1. Colaborador deve estar em um projeto e ter permissão para alterar o projeto. 

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Issues”.
1. O usuário seleciona a checkbox da issue que deseja atribuir um responsável.
1. O usuário clica em "Assign".
1. O usuário seleciona o responsável.
1. O caso de uso é encerrado.

#### Fluxo Alternativo (FA)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Pull requests”.
1. O usuário seleciona a checkbox do item que deseja atribuir um responsável.
1. O usuário clica em "Assign".
1. O usuário seleciona o responsável.
1. O caso de uso é encerrado.

#### Pós-condições
*  Um item conterá um responsável.

### UC-06 Criar Coluna

#### Atores  
Colaborador

#### Pré-Condições
1. Colaborador deve estar logado em sua conta
1. Colaborador deve estar em um projeto e ter permissão para alterar o projeto. 

#### Fluxo Principal (FP)

1. O usuário acessa a página principal do repositório.
1. O usuário clica em “Projects”.
1. O usuário seleciona o project que deseja criar uma coluna.
1. O usuário clica em "Add column".
1. O usuário digita um nome para a coluna.
1. O usuário clica em "Create column".
1. O caso de uso é encerrado.

#### Fluxos de Exceção (FE)

**Botão "Create milestone" bloqueado porque campo nome está em branco na criação de uma coluna**

1. Esse fluxo é chamado no passo 4 do FP.
1. Botão fica bloqueado.
1. O usuário digita um nome para a coluna
1. O caso de uso retorna ao fluxo de origem.

#### Pós-condições
*  Uma coluna será adicionada para ser utilizada em um project.


