## 1. Introdução

Lorem ipsum

## 2. Identificação dos atores
| Ator   |      Nome do Ator      |  Descrição Ator |
|--------|:----------------------:|:----------------:|
| Ator 01 |  Colaborador | Uma pessoa que está envolvida que esta na sua organização e que possa ler, escrever ou permissões de administrador para um ou mais repositórios na sua organização.  |
| Ator 02 |    Contribuidor   |  Um colaborador é alguém que contribuiu para um projeto, que já fez um Pull-Request e foi aceito, mas não possui acesso ao colaborador. |
| Ator 03 | Sistema | O próprio GitHub em si |

## 3. Identificação dos Casos de Uso
| #UC   |      Nome UC      |  Descrição UC |
|--------|:----------------------:|:----------------:|
| UC-01 |  Criar Página na Wiki | Permitir a criação de páginas na Wiki do repositório.  |
| UC-02 |  Editar Página da Wiki | Permitir a edição de páginas existentes na wiki.  |
| UC-03 |  Apagar Página da Wiki | Permitir a exclusão de páginas existentes na wiki.  |
| UC-04 |  Ver Histórico de Alterações da Página | Permitir a visualização do histórico de alterações de páginas da wiki.  |
| UC-05 |  Comparar Histórico de Alterações | Permitir a visualização de diferenças entre duas versões de uma página da wiki.  |

## 5. Diagrama de Casos de Uso

<a href="https://ibb.co/mrbYuQ"><img src="https://preview.ibb.co/fRX6EQ/use_case_diagram.png" alt="use_case_diagram" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'> Diagrama de Caso de Uso </a><br />

## 6. Espeficiação dos Casos de Uso

### 1. UC-01 Criar Página na Wiki

**Atores**: Colaborador

**Pré-Condições**:
1. Colaborar deve estar logado em sua conta
2. A wiki do repositório deve estar habilitada.

**Fluxo Principal**:
1. O colaborador entra no repositório do projeto e clica em "Wiki"
2. O colaborador clica em "New Page"
3. O colaborador preenche as informações da página:
  * Título;
  * Conteúdo da Página.
4. O colaborador preenche, opcionalmente, o campo "Edit Message" para descrever o commit.
5. O colaborador clica em "Save Page".

**Fluxo Alternativo:**

**Fluxo Exceção:**
