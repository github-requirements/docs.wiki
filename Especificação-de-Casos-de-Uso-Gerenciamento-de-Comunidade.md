# DOCUMENTO DE CASOS DE USOS 
## Tema: Gerenciamento de Comunidade | Grupo: GitHub
### Aluno responsável: Weyler Almeida Gomes


## 1. Introdução
Através de uma análise profunda da equipe, foi decidido "dividir" o GitHub em funcionalidades principais (onde o próprio GitHub define essas funcionalidades principais) e cada integrante(es) da equipe ficou responsável em elaborar o Diagrama de Casos de Uso e a Especificação de Casos de Uso. Logo a funcionalidade Gerenciamento de Comunidade ficou de responsabilidade do aluno Weyler Almeida.


## 2. Identificação dos atores
| Ator   |      Nome do Ator      |  Descrição Ator |
|--------|:----------------------:|:----------------:|
| Ator 01 | Usuário | Pessoa comum que tenha acesso ao site. |
| Ator 02 |  Colaborador | Uma pessoa que está envolvida que esta na sua organização e que possa ler, escrever ou permissões de administrador para um ou mais repositórios na sua organização.  |
| Ator 03 | Membro | Usuário que possui permissões reduzidas com relação ao colaborador de uma organização. |
| Ator 04 | Sistema | O próprio GitHub em si. |

## 3. Identificação dos Casos de Uso
| #UC   |      Nome UC      |
|--------|:----------------------:|
| UC-01 |  Criar organização |
| UC-02 |  Convidar membros para a organização |
| UC-03 |  Remover membros da organização  |
| UC-04 |  Mudar permissão de membros  |
| UC-05 |  Criar time |
| UC-06 |  Renomear time |
| UC-07 |  Remover time |
| UC-08 |  Mudar visibilidade do time |

## 5. Diagrama de Caso de Uso

![gerenciamento de comunidade](https://user-images.githubusercontent.com/21064965/32178249-68ddfee6-bd73-11e7-951f-5d2ac1822aa6.png)

## 6. Detalhamento dos Casos de Uso

### 1. UC-01 Criar Organização

**Atores**: Usuário, Sistema

**Pré-Condições**:
1. O usuário deve estar logado em sua conta.

**Fluxo Princicpal**:

1. Usuário abre a aba de seu perfil e entra em configurações.
2. Usuário acessa a parte de organizações e clica em “New organization”.
3. Usuário adiciona o nome e o e-mail da organização. – FE1 e FE2
4. Usuário escolhe o plano de pagamento. – FA2
5. Usuário escolhe se a organização pertence a uma empresa. – FA3
6. Sistema habilita o botão de confirmação.
7. Usuário confirma a criação da organização.
8. Sistema leva o usuário até a página principal de sua organização.
9. Usuário torna-se colaborador da organização.


**Acesso alternativo à página de criação da organização**

1. Usuário acessa a barra de rolagem com o seu nome na página principal de seu perfil.
2. Usuário clica em “Create organization”.
3. Caso de uso retorna ao FP3.


**Planos não gratuitos de pagamento**

1. Usuário escolhe entre o plano TEAM e o plano BUSINESS.
2. Sistema acrescenta campos de informações que o usuário deve preencher.
3. Usuário entra com o número de usuários máximo na organização.
4. Sistema adequa o valor mensal do plano com relação ao valor digitado pelo usuário.
5. Usuário informa os dados do cartão ou efetua o pagamento pelo serviço PayPal. – FE3
6. Caso de uso retorna ao FP5.

**Organização pertence a uma empresa**

1. Usuário seleciona a opção em que a organização pertence a uma empresa.
2. Sistema acrescenta um campo para a inserção do nome da empresa.
3. Usuário insere o nome da empresa.
4. Caso retorna ao FP6.


**Nome da organização inválido**

1. Usuário digita um nome já utilizado por outra organização.
2. Sistema notifica o usuário com uma mensagem de erro.
3. Sistema aguarda alteração do nome.

**E-mail inválido**

1. Usuário insere um e-mail inválido na página de criação da organização.
2. Sistema notifica o usuário com uma mensagem de erro.
3. Sistema aguarda alteração do e-mail.

**Erro no processo de pagamento**

1. Usuário insere informações inválidas na sessão de pagamento.
2. Usuário confirma a criação da organização.
3. Sistema retorna à página de criação.
4. Sistema notifica o usuário com uma mensagem de erro.


**Pós-condições**:
A organização é criada e passa a ser listada na página de organizações do perfil do usuário. O usuário pode adicionar/remover membros, mudar permissões de membros, criar times, etc.


### UC-02 Convidar membros da organização

#### Atores
Contribuidor, Sistema.

#### Condições

##### _Pré-condições_
<p align="justify">
Caso o usuário contribuidor queira aceitar um pull request aberto, é necessário que o mesmo esteja logado no sistema e tenha as devidas permissões no repositório, além de existir um pull request aberto.
</p>

##### _Pós-condições_

O colaborador deve estar logado em sua conta.
O colaborador deve ter criado uma organização ou ter status de administrador em uma organização que foi convidado.

#### Fluxo de Eventos

#### Fluxo Principal

1. Colaborador clica em sua foto de perfil e em “Your Profile”.
2. Colaborador seleciona usa organização.
3. Colaborador seleciona a aba “People” e clica em “Invite member”.
4. Colaborador insere o nome ou o e-mail da pessoa que se quer convidar. – FE1
5. Colaborador escolhe os privilégios da pessoa na organização.
6. Colaborador confirma o envio do convite.


#### Fluxos Alternativos

##### Não se aplica

#### Fluxo de Exceção

##### [FE01] - Usuário não encontrado

1. Colaborador insere o nome/e-mail de usuário não cadastrado no sistema.
2. Sistema notifica o usuário com uma mensagem de aviso.
3. Sistema aguarda a alteração.

##### _Pós-condições_
Convite enviado: Após a finalização do caso de uso, um e-mail é enviado para o usuário que está sendo convidado.