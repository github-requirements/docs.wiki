# DOCUMENTO DE CASOS DE USOS 
## Tema: Revisão de Código | Grupo: GitHub
### Alunos responsáveis: Varley Silva e Victor Leite


## 1. Introdução
Através de uma análise profunda da equipe, foi decidido "dividir" o GitHub em funcionalidades principais (onde o próprio GitHub define essas funcionalidades principais) e cada integrante(es) da equipe ficou responsável em elaborar o Diagrama de Casos de Uso e a Especificação de Casos de Uso. Logo a funcionalidade Revisão de Código (Code Review) ficou de responsabilidade dos alunos Varley Silva e Victor Leite.


## 2. Identificação dos atores
| Ator   |      Nome do Ator      |  Descrição Ator |
|--------|:----------------------:|:----------------:|
| Ator 01 |  Colaborador | Uma pessoa que está envolvida que esta na sua organização e que possa ler, escrever ou permissões de administrador para um ou mais repositórios na sua organização.  |
| Ator 02 |    Contribuidor   |  Um colaborador é alguém que contribuiu para um projeto, que já fez um Pull-Request e foi aceito, mas não possui acesso ao colaborador. |
| Ator 03 | Sistema | O próprio GitHub em si |

## 3. Identificação dos Casos de Uso
| #UC   |      Nome UC      |  Descrição UC |
|--------|:----------------------:|:----------------:|
| UC-01 |  Abrir Pull-Request | Envio de commits de uma branch para outra com necessidade de verificações  |
| UC-02 |  Disparar e-mails | Insira aqui a descrição  |
| UC-03 |  Selecionar branch de destino | Insira aqui a descrição  |
| UC-04 |  Requerer Review | Insira aqui a descrição  |
| UC-05 |  Discutir Código | Insira aqui a descrição  |
| UC-06 |  Iniciar Integração Contínua | Insira aqui a descrição  |
| UC-07 |  Fechar Pull-Request | Insira aqui a descrição  |
| UC-08 |  Aceitar Pull-Request | Merge dos commits de um pull request aberto à branch destino  |
| UC-09 |  Utilizar Diff | Insira aqui a descrição  |
| UC-10 |  Revisar Código | Insira aqui a descrição  |
| UC-11 |  Comentar | Insira aqui a descrição  |

## 5. Diagrama de Caso de Uso

<a href="https://ibb.co/mrbYuQ"><img src="https://preview.ibb.co/fRX6EQ/use_case_diagram.png" alt="use_case_diagram" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'> Diagrama de Caso de Uso </a><br />

## 6. Detalhamento dos Casos de Uso

### 1. UC-01 Abrir Pull-Request

**Atores**: Colaborador

**Pré-Condições**:
1. Colaborar deve estar logado em sua conta
1. Colaborador deve ter enviado commits para o GitHub
1. O projeto deve ter ao menos duas branchs

**Fluxo Princicpal**:
1. O colaborador entra no repositório do projeto e clica em "Pull Requests"
2. O colaborador seleciona a branch de destino das mudanças propostas
3. O colaborador preenche as informações de título e comentário do Pull Request.
4. O colaborador clica em "Create Pull Request"
5. O Pull Request é criado
6. O colaborador adiciona revisores ao Pull Request

**Fluxo Alternativo A**
1. Antes do passo 1 do **Fluxo Básico** se o colaborador acaba de enviar um commit para uma branch (a não ser a branch principal):
2. O sistema irá apresentar um botão "Open Pull Request"
3. O fluxo retorna para o passo 2 do fluxo básico

**Fluxo Alternativo B**
1. Antes do passo 1 do **Fluxo Básico** se o colaborador fez um fork do repositório e fez alterações no fora, ele pode solicitar a abertura de um Pull Request no repositório upstream
2. Colaborador acessa repositório fora
2. Colaborador clica em "New Pull Request"
3. O fluxo retorna para o passo 2 do fluxo básico

**Fluxo de Exceção A**
1. No passo 2 do **Fluxo Básico**  o colaborador pode receber um aviso de incompabilidade
2. O colaborador analisa o conflito 
3. O fluxo retorna para o passo 3 do fluxo básico

**Pós-condições**:
* **Pull Request criado**: O Pull Request é criado e passa ser listado na página de Pull Requests do repositório. E o colaborador pode adicionar revisores (contribuidores) para revisar as alterações feitas.