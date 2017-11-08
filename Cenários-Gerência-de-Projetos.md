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
| UC-03 |  Criar Task List | Uma lista de tarefas.  |
| UC-04 |  Criar Label | Uma característica ou tipo de uma Issue  |
| UC-05 | Criar Milestone | Componente que informará sobre o projeto como um todo  |
| UC-06 | Criar Assign | A atribuição de responsabilidades. |
| UC-07 | Criar Coluna | Um componentes que armazena outros componentes em uma Project Board  |

## 4. Diagrama de Caso de Uso

<a href="https://ibb.co/mrbYuQ"><img src=" GerênciadeProjetosVD.jpg" alt="use_case_diagram" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'> Diagrama de Caso de Uso </a><br />

## 5. Especificação dos Casos de Uso

### UC-04 Criar Label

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
*  Uma label é criada e fica dispoível para ser ultilizada na lista de Labels 

