## Cenários relaciodados à feature _**Code Review**_ do Github
Autores: Varley e Victor
### C1 - Abrir um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo)
| **Titulo**  | Abrir um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) |
| ------------- | ------------- |
| **Objetivo** | Disponibilizar alterações realizadas para visualização de outros desenvolvedores e/ou gerentes |
| **Contexto** | Após FINALIZAR alterações e realizar os PUSHs |
| **Atores** | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, arquivos |
| **Episódios** | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) realiza alterações no código ou implementa novo código em NOVA [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) realiza [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit) das alterações feitas |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) realiza push dos [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s feitos na nova [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) abre [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) para avaliação do código contido na [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) |
| **Restrição** | Código ter sido desenvolvido em uma [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) separada da [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |

### C2 - Aceitar um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo)
| **Titulo**  | Aceitar um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) |
| ------------- | ------------- |
| **Objetivo** | Realizar merge das alterações realizadas numa [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) à [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| **Contexto** | Após um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) ter sido ABERTO |
| **Atores** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador), [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, arquivos, [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Episódios** | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) e [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) DISCUTEM o código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) e [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) e/ou gerentes certificam-se de que o código está CORRETO |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) aceita o [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Restrição** | Haver um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| | O código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto estar correto |
| **Exceção** | O código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto NÃO estar correto |

### C3 - Fechar um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo)
| **Titulo**  | Fechar um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) |
| ------------- | ------------- |
| **Objetivo** | Fechar um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto SEM REALIZAR MERGE das alteração realizadas à [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| **Contexto** | Quando código não é necessário |
| **Atores** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, arquivos, [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Episódios** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) percebe que o código não é necessário ou que outra solução foi implementada em uma [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) diferente |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) ou gerente fecha [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Restrição** | Haver um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Exceção** | [Pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto ser aceito |

### C4 - Utilizar o diff no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto
| **Titulo**  | Utilizar o diff no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| ------------- | ------------- |
| **Objetivo** | Visualizar alterações realizadas no código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto  |
| **Contexto** | ANTES de aceitar ou fechar [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Atores** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador)  |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, arquivos, [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto, código |
| **Episódios** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) verifica que há um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto  |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) desejam visualiza as alterações realizadas pelo código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto em comparação à [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) clica no link "Files changed" na página do [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) visualiza as linhas de código que foram alteradas, adicionadas ou excluídas ao código da [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| **Restrição** | Haver um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |

### C5 - Discutir o código do [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto
| **Titulo**  | Discutir o código do [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| ------------- | ------------- |
| **Objetivo** | Certificar-se de que o código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto está correto |
| **Contexto** | ANTES de aceitar ou fechar [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| **Atores** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, arquivos, [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto, código |
| **Episódios** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) verificam que há um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto  |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) visualizam as alterações realizadas pelo código contido no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto em comparação à [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) clicam no link "Files changed" na página do [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) visualizam as linhas de código que foram alteradas, adicionadas ou excluídas ao código da [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) principal |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) clicam no link para comentar a linha do código, todo o código ou requerir uma revisão |
| **Restrição** | Haver um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) aberto |

### C6 - Efetuar um rebase
| **Titulo**  | Efetuar um rebase |
| ------------- | ------------- |
| **Objetivo** | Atualizar a [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) corrente com uma nova versão da mesma ou de outra [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) |
| **Contexto** | ANTES/DEPOIS de efetuar um push/[commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit) |
| **Atores** | Colaborador e Contribuidor |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s |
| **Episódios** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) realiza um [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit) e/ou deseja realizar um push |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) verifica que houve ou não mudanças |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) realiza o rebase para atualizar sua [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) com a [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch) de destino |

### C6 - Requerir review
| **Titulo**  | Requerir review |
| ------------- | ------------- |
| **Objetivo** | Solicitar review de seu código no [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) |
| **Contexto** | APÓS abrir um [pull-request](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#pull-request-substantivo) |
| **Atores** | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) |
| **Recursos** | [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)es, [commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, pull-request aberto, código, arquivos |
| **Episódios** | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) abre um pull-request |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor)  navega até a pagina do pull-request |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) ou Gerente clica no link _**Reviewers**_ |
| | [Contribuidor](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#contribuidor) ou Gerente digita ou clica no nome da pessoa a quem a quem será solicitada a revisão do código |
| **Restrição** | Haver um pull-request aberto |
| | A pessoa a quem será solicitada a revisão do código do pull-request aberto deve estar incluída no repositório do projeto |

### C7 - Utilizar blame view
| **Titulo**  | Utilizar blame view |
| ------------- | ------------- |
| **Objetivo** | Ver como estava um arquivo antes de uma mudança em particular   |
| **Contexto** | Código está hospedado no GitHub e foi feito uma alteração |
| **Atores** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) |
| **Recursos** | [Commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s |
| **Episódios** | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) navega para a página principal do _repsitório_  |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) clica no arquivo que se quer checar história de mudanças  |
| | [Colaborador](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#colaborador) clicam em _Blame_ para abrir o _blame view_ |
| **Restrição** | Ser o primeiro _[commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)_ |

### C8 - Resolver um conflito de _merge_ no GitHub
| **Titulo**  | Resolver um conflito de _merge_ no GitHub |
| ------------- | ------------- |
| **Objetivo** | _Merjar_ pull requests resolvendo simples conflitos no GitHub  |
| **Contexto** | Foi aberto um Pull Request e o GitHub alertou que há conflitos |
| **Atores** | Colaborador e Contribuidor |
| **Recursos** | [Commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)s, pull-request aberto |
| **Episódios** | Desenvolvedor navega para a página principal do _repsitório_  |
| | Desenvolvedor clica em Pull requests  |
| | Desenvolvedor clica na lista dos Pull requests naquele que estiver com um "x em vermelho" |
| | Desenvolvedor clica no botão "Resolve conflicts" |
| | Desenvolvedor decide o que fica e o que irá sair do código em conflito |
| | Desenvolvedor clica em "Mark as resolved" |
| **Restrição** | Haver conflitos, Haver Pull Requests abertos |

### C9 - Revisar Pull-Rquest
| **Titulo**  | Revisar Pull-Rquest |
| ------------- | ------------- |
| **Objetivo** | Revisar o código vindo do Pull-Request aberto  |
| **Contexto** | Foi aberto um Pull Request, o Contribuidor selecionou um colaborador para revisar o código |
| **Atores** | Contribuidor e Colaborador |
| **Recursos** | [Commit](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#commit)s, [branch](https://github.com/github-requirements/docs/wiki/L%C3%A9xicos#branch)s, pull-request aberto |
| **Episódios** | Colaborador navega para a página principal do _repsitório_  |
| | Colaborador clica em notificações  |
| | Colaborador seleciona a notificação onde mostra que ele foi marcado como revisor de um Pull-Request |
| | Colaborador revisa o código  |
| **Restrição** | Haver Pull Requests abertos, ser marcado como revisor |