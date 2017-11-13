Léxico é o conjunto de palavras existente em um determinado idioma, que as pessoas têm à disposição para expressar-se, oralmente ou por escrito em seu contexto. O sistema léxico um acervo geolinguístico que é transmitido entre gerações; traduz a experiência cultural acumulada por uma sociedade através do tempo; patrimônio vocabular de uma comunidade linguística através de sua história.

Na engenharia de requisitos, o significado de léxico não se mostra muito diferente, porém o foco deste artefato é explicar termos técnicos que são utilizados para a construção de determinados cenários e auxiliam na compreensão da totalidade do projeto de levantamento e análise dos requisitos. Estão elencados, em ordem alfabética o léxico do projeto, que podem ser acessados também através da leitura dos cenários propostos.

## Símbolos
#### .gitignore
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É o arquivo criado automaticamente ou manualmente para definir quais arquivos não serão levados ao [repositório remoto](#reposit%C3%B3rio-remoto)  |
| **Impacto**     | Caso utilizado o .gitignore, evita-se uma sobrecarga ou a publicação de arquivos indevidos no [repositório remoto](#reposit%C3%B3rio-remoto) |

<!-- ## A -->

## B
#### Branch
| **Tipo** | Objeto|
| ------------- | ------------- |
| **Noção** | Ramo paralelo de desenvolvimento |
| | É utilizado para implementar um código paralelamente à outro |
| **Impacto** | [Desenvolvedor](#usuário) cria uma branch |
| | [Desenvolvedor](#usuário) realizar [merge](#merge) de duas branches |
| **Sinônimos** | Ramo, thread |

#### Branch Primária
| **Tipo** | Objeto|
| ------------- | ------------- |
| **Noção** | [Ramo](#branch) principal de um [repositório](#reposit%C3%B3rio) |
| **Impacto** | As [branches](#branch) são referenciadas com base na branch principal |
| **Sinônimos** | branch estável, branch principal, branch master, master |

## C
#### Checkout
| **Tipo**         | Verbo |
| ------------- | ------------- |
| **Noção**       | Troca de [branch](#branch) ou restaura arquivos da árvore de trabalho  |
| **Impacto**     | Atualiza arquivos na árvore de trabalho para coincidir com a versão no índice ou um [commit](#commit) específico. Se nenhum caminho é fornecido, também atualizará [HEAD](#head) para configurar [commit](#commit) especificado como o [commit](#commit) atual. |
| **Sinônimos** | Desenvolvedor, usuário |

#### Code
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Comandos ou textos em liguagem de programação implementados pelo [desenvolvedor](#usuário) |
| **Impacto** | [Desenvolvedor](#usuário) implementa o código para a funcionalidade de pesquisa do sistema |
| | [Desenvolvedor](#usuário) abre um pull-request com o código desenvolvido |
| | [Desenvolvedor](#usuário) revisa o código |
| **Sinônimos** | Comandos, texto em liguagem de programação, código |


#### Code Review
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Efetuado por um ou mais [desenvolvedores](#colaborador) |
| | Ação de revisar o [código](#code) contido (ou não) em um [pull-request](#pull-request) |
| **Impacto** | [Desenvolvedor](#contribuidor) solicita code review para seu [pull-request](#pull-request) |
| | Um [desenvolvedor](#colaborador) realiza o code review do [código](#code) |
| **Sinônimos** | Revisar, avaliar [código](#code) |

#### Clone
| **Tipo** | Verbo |
| ------------- | ------------- |
| **Noção** | É o ato de copiar um [repositório remoto](#reposit%C3%B3rio-remoto) para uma máquina |
| **Impacto** | O [repositório](#reposit%C3%B3rio-remoto) é copiado inteiramente para a máquina desejada e não fica atrelado a uma conta do [usuário](#usuário) que o clonou |
| **Sinônimos** | copiar, download do repositório |


#### Commit
| **Tipo**         | Verbo/Objeto |
| ------------- | ------------- |
| **Noção**       | É o nome dado ao ato de encapsular e submeter um grupo de código ao [repositório](#repositório), coloquialmente a ação pode ser referenciada como *commitar*.  |
| **Impacto**     | O grupo de arquivos selecionados são reservados e preparados para serem enviados como commit ao [repositório remoto](#repositório-remoto). |

#### Contribuidor
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É um tipo de [usuário](#usuário) que teve um [pull request mesclado](#merge-pull-request) ao projeto. É diferente de [colaborador](#colaborador).  |
| **Impacto**     | O seu nome é incluído no projeto como contribuidor. |
| **Sinônimos** | Desenvolvedor, usuário |


#### Colaborador
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É um tipo de usuário que possui total controle do [repositório remoto](#reposit%C3%B3rio-remoto)  |
| **Impacto**     | Pode realizar todas as ações de gerenciamento em um [repositório](#repositório-remoto), inclusive alterações de configuração.  |
| **Sinônimos** | Desenvolvedor, usuário |


## D
#### Downstream
| **Tipo** | Estado |
| ------------- | ------------- |
| **Noção** | São [branches](#branch) e/ou [repositórios](#repositório-remoto), criados a partir da [branch primária](#branch-primária), por meio de um [clone](#clone) ou [checkout](#checkout). |
| **Impacto** | A [branch](#branch) ou [repositório](#repositório) toma sempre como referência a [upstream](#upstream)  |

#### Documentação
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | É uma coleção de documentos que descrevem o funcionamento de um software |
| **Impacto** | Os documentos são disponibilizados no [repositório](#repositório-remoto), ou na [wiki](#wiki) em formato de páginas  |
| **Sinônimos** | Afertatos de software  |

<!-- ## E -->

## F
#### Fetch
| **Tipo**         | Verbo |
| ------------- | ------------- |
| **Noção**       | É o procedimento de verificação de alterações disponíveis no [repositório remoto](#reposit%C3%B3rio-remoto), porém sem a realização do [pull](#pull) e é realizado pelo [usuário](#usuário). |
  | **Impacto**     | As mudanças são disponibilizadas na máquina local do [usuário](#usuário). O [usuário](#usuário) pode consultar as alterações realizadas antes de realizar um [merge](#merge).  |
| **Sinônimos** | Pegar, consultar |

## G
#### Git
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É um software de versionamento de código, utilizada em sua versão para usuários comuns, por meio de terminal, porém também utilizada por alguns clientes gráficos. É a base do [Github](#github) |
| **Impacto**     | A existência do Git é o que possibilita qualquer funcionamento do [Github](#github), do [versionamento](#versionamento) de [código](#código) e da comunidade mundial de [códigos abertos](open-source)  |

#### Github
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É a plataforma web que permite a interação entre [usuários](#usuário) e a plataforma e infraestrutura do Github, é o principal site de acesso ao Github |
| **Impacto**     | É o centralizador da plataforma de versionamento que utiliza o [Git](#git) como base para o [gerenciamento de versões](#versionamento)  |

## H
#### HEAD
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | É o nome dado ao [commit](#commit) o qual, a árvore de trabalho atual, foi instanciada. Cada [branch](#branch) possui uma HEAD. |
| **Impacto**     | Novos [commits](#commit) são adicionados a HEAD. |


## I
#### Issue
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | Descreve, geralmente, um problema ou uma dúvida acerca do [projeto](#projeto). Sua ultilização também é relevante para rastrear o que tem sido feito no [projeto](#projeto)|
  | **Impacto**     | A existência de uma [issue](#issue) possibilita haver uma gerência efetiva no desenvolvimento do [projeto](projeto) |
  |  **Sinônimos** | Problemas, bugs |

<!--
## J

## K -->

## L
#### label
| **Tipo**         |  Objeto |
| ------------- | ------------- |
| **Noção**       |Uma etiqueta que  define uma caracterítica em especial de uma [issue](#issue), uma label revela o tipo da [issue](#issue)|
| **Impacto**     |Atribuir uma label a uma [issue](#issue) habilita a aplicação de filtros por tipo de [issue](#issue) desejada ajudando a gerência do [projeto](#projeto) na classificação dos problemas. |
| **Sinônimos** | etiqueta, tag  |

## M
#### Merge

| **Tipo**     | Verbo    |
| ------------- | ------------- |
| **Noção**       | É o procedimento de mesclar duas [branches](#branch) |
| **Impacto**     | Uma [branch](#branch) é mesclada a outra. Os [commits](#commit) de uma [branch](#branch) são adicionados ao registro de [commits](#commit) de outra [branch](#branch)  |
| **Sinônimos** | Mesclar |

#### Merge Pull-Request
| **Tipo**         | Verbo |
| ------------- | ------------- |
| **Noção**       | É o procedimento de mesclar alterações feitas por um [colaborador](#colaborador) ou um [contribuidor](#contribuidor) ao [repositório](#repositório-remoto) do [projeto](#projeto). |
| **Impacto**     | As alterações são disponibilizadas no [repositório](#repositório-remoto). O [usuário](#usuário) é incluído como [colaborador](#colaborador), ou [contribuidor](#contribuidor) se ele não tiver acesso de escrita ao [repositório](#repositório-remoto). |

#### Membro
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | [Usuário](#usuário) que possui permissões reduzidas com relação ao [colaborador](#colaborador) de uma [organização](#organização) |
| **Impacto** | Realiza as ações: criar um [time](#time), renomear [time](#time), remover [time](#time), mudar visibilidade do [time](#time). |

#### Milestone
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Uma ferramenta que rastreia o progresso do grupo através de [issues](#issues) ou [pull requests](#pull-request) no [repositório](#repositório-remoto)|
| **Impacto** | A existência de uma [issue](#issue) possibilita haver uma gerência efetiva do [projeto](#projeto) como um todo durante o desenvolvimento |

<!-- ## N -->

## O
#### Organização
| **Tipo** | Organização |
| ------------- | ------------- |
| **Noção** | Conta compartilhada por empresas e [projetos](#projeto) [open-source](#open-source). |
| | Os [membros](#membro) colaboram em vários [projetos](#projeto) dentro de uma [organização](#organização). |
| **Impacto** | Inserção/exclusão de [membros](#membro) na [organização](#organização). |
| | Adicionar e excluir [times](#time) da [organização](#organização). |
| | Adicionar [colaboradores](#colaborador) aos [repositórios](#repositório). |
| | Excluir a conta da [organização](#organização). |

## O
#### open-source
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Denotação para softwares cujo [código-fonte](#code) é livremente distribuído e pode ser redistribuído ou modificado. |
| **Impacto** | [Código-fonte](#code) é distribuído livremente |
| **Sinônimos** | código-aberto |

## P
#### Perfil
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | É uma página que contém informações como [repositórios](#repositório-remoto), [favoritos](#star), seguidores e outros [usuários](#usuário) que o [usuário](#usuário) segue. |
| **Impacto** | Informações pessoais como e-mail, local, [organizações](#organização) e gráfico de [contribuições](#contribuidor) são apresentadas. |
| **Sinônimos** | Profile, página pessoal |

#### Projeto
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Um projeto é um empreendimento temporário realizado para criar um produto, serviço ou software exclusivo. |
| **Impacto** | Softwares, produtos, serviços são criados a partir da colaboração entre [usuários](#usuário) do [GitHub](#github) |

#### Pull
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | [Mesclagem](#merge) de alterações no [repositório remoto](#repositório-remoto) ao [repositório local](#repositório-local). |
| | É efetuado quando deseja-se _importar_ (pull) o [código](#code) de uma [branch](#branch) remota para uma [branch](#branch) local |
| **Impacto** | [Colaborador](#colaborador) realiza um pull da [branch master](#branch-primária) |
| **Sinônimos** | Importar, puxar |

#### Pull Request
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       | Tarefa realizada pelo [contribuidor](#contribuidor) envolvido com a funcionalidade, acontece quando um conjunto de [commits](#commits) é realizado e outro [colaborador](#colaborador) verifica se o pedido cumpre os critérios definidos previamente. Ao aceito, a funcionalidade é transferida para outra [branch](#branch) ou [repositório remoto](#repositório-remoto) |
| **Impacto**     | O [projeto](#projeto) recebe uma nova funcionalidade ou correção |


#### Pull Request Aberto
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Um [contribuidor](#contribuidor) abre a requisição de envio de um conjunto de [commits](#commit) para outra [branch](#branch), alterando o estado do mesmo para aberto |
| **Impacto**   | Quando um [colaborador](#colaborador) aceita o [pull request](#pull-request), o mesmo é fechado, tornando um [pull request fechado](#pull-request-fechado) |

#### Pull Request Fechado
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Um [colaborador](#colaborador) aceita um [pull request aberto](#pull-request-aberto) e o estado do mesmo é alterado para *fechado* |
| **Impacto**   | Um [pull request](#pull-request) é considerado [mesclado](#merge) e é fechado |


#### Project Board
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | São constituídas por [issues](#issue), [pull requests](#pull-request) e notas que são classificados como cards em colunas de sua escolha. |
| **Impacto**   | Um ambiente de gerenciamento é criado |

<!-- ## Q -->

## R
#### Repositório
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | É um termo que denota o lugar onde se guarda diversas [versões](#versionar) através do registro de [commits](#commits), podendo ser dividido em várias [branches](#branch), além de conter outras informações de um software.  |
| **Impacto**   | Versões diferentes do [código](#code) são armanezadas no repositório.  |

#### Repositório Local
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Repositório [Git](#git) que é criado na máquina do [usuário](#usuário), iniciado através de um comando ou com a [clonagem](#clone) de um [repositório remoto](#repositório-remoto). Sua utilização independe do [Github](#github) |
| **Impacto**   | Objeto nos qual ações como [push](#push) , [pull](#pull) e [commit](#commit) são realizados e abriga as alterações anteriores à um [push](#push)  |

#### Repositório Remoto
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Repositório [Git](#git) que é hospedado no [Github](#github), que o foco é abrigar um repositório previamente [local](#repositório-local) e agora pode ser compartilhado e utilizado por diversos [colaboradores](#colaborador). |
| **Impacto**   | Objeto nos qual ações como [push](#push), [pull](#pull) e [commit](#commit) são realizadas e abriga as alterações posteriores à um [push](#push). Todas as referências em relação ao [Github](#github) são utilizadas neste [repositório](#repositório)  |

## S

#### Star
| **Tipo**         | Verbo |
| ------------- | ------------- |
| **Noção**       | É o ato de favoritar um repositório do [GitHub](#github). Assim o [usuário](#usuário) consegue rastrear [repositórios](#reposit%C3%B3rio-remoto) que ele julgue interessantes. |
| **Impacto**     | O [repositório](#repositório-remoto) favoritado passa a ser mostrado no [perfil](#perfil) do [usuário](#usuário), na aba "Stars"|
| **Sinônimos**     |Favoritar|

## T

#### Task
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**       |È uma tarefa dentro de uma lista de tarefas definidas apartir da repartição de uma [issue](#issue) |
| **Impacto**     |A existência de uma task permite tratar uma [issue](#issue) como um processo , no qual cada task concluída mais próximo está de toda [issue](#issue) ser resolvida|
| **Sinônimos** | tarefa |

#### Time
| **Tipo** | Time |
| ------------- | ------------- |
| **Noção** | Grupos de membros de uma [organização](#organização). |
| **Impacto** | Inserção/exclusão de membros no time. |
| | Alterar a visibilidade do time. |
| | Renomear o time. |
| | Excluir o time. |
| **Sinônimos** | equipe |

#### Time filho
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | O time filho pertence à um único [time pai](#time-pai). |
| **Impacto** | Quando se adiciona um time filho ao [time](#time), o [time](#time) passa a ser: ESTADO - [Time pai](#time-pai). |

#### Time pai
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | O [time pai](#time-pai) possui um ou mais [time(s) filho(s)](#time-filho). |
| **Impacto** | Um [time](#time), quando adicionado à um [time pai](#time-pai), passa a ser: ESTADO - [Time filho](#time). |

#### Time secreto
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Um time secreto só é visível para os membros do [time](#time) e para os [colaboradores](#colaboradores) da [organização](#organização). |
| **Impacto** | Quando o [usuário](#usuário) altera a visibilidade de um [time](#time): ESTADO – [Time está visível](#time-visível). |

#### Time visível
| **Tipo** | Objeto |
| ------------- | ------------- |
| **Noção** | Um time visível pode ser visto e mencionado por todos os membros de uma [organização](#organização). |
| **Impacto** | Quando o [usuário](#usuário) altera a visibilidade de um [time](#time): ESTADO – [Time está secreto](#time-secreto). |

## U
#### Upstream
| **Tipo**         | Estado |
| ------------- | ------------- |
| **Noção**     | Refere-se a uma [branch](#branch) ou [fork](#fork), a [branch primária](#branch-primária), no [repositório](#reposit%C3%B3rio-remoto) original é referenciada como *upstream*. |
| **Impacto**   | A upstream pode ser a principal origem das mudanças futuras, já que as outras [branches](#branch) são chamadas de [*downstream*](#downstream).  |
#### Usuário
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Usuário da plataforma [GitHub](#github) |
| **Impacto**   | Cria conta no [GitHub](#github), usa a plataforma. |
| **Sinônimos**   | Desenvolvedor, colaborador, contribuidor |

## V
#### Versionar
| **Tipo**         | Verbo |
| ------------- | ------------- |
| **Noção**     | Guardar diferentes versões de um [código](#code). |
| **Impacto**   | As alterações são aplicadas ao [código](#code), porém há o rastreio de alterações anteriores. |


## W
#### Wiki
| **Tipo**         | Objeto |
| ------------- | ------------- |
| **Noção**     | Recurso do [repositório remoto](#reposit%C3%B3rio-remoto) onde é possível compartilhar [documentação](#documentação) do projeto. |
| **Impacto**   | Páginas são criadas para compartilhamento de diversos artefatos do [projeto](#projeto), tais como o desenho, manifestos e princípios. |

<!--
## X

## Y

## Z -->
