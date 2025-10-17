### Casos de Uso
Casos de uso são descrições de como os utilizadores (ou outros sistemas) interagem com um sistema para atingir um objetivo, descrevendo uma sequência de ações e um resultado de valor para o utilizador.

> “Um caso de uso descreve como um ator externo interage com o sistema para alcançar um objetivo de negócio.”
> - Booch, Rumbaugh e Jacobson
***

### Diagrama
<img width="920" height="822" alt="CASOS DE USO DEF" src="https://github.com/user-attachments/assets/2b73a7d4-2a38-4591-9ab6-7cfbde3c8a36" />

### Tabela de Rastreabilidade: Requisitos vs Casos de Uso
| Requisito | Caso de Uso |
| --- | --- |
| RF01 | UC-01 |
| RF02 | UC-02 |
| RF13 | UC-03 |
| RF04 | UC-04 |
| RF04 | UC-05 |
| RF03 | UC-06 |
| RF08 | UC-07 |
| RF13 | UC-08 |
| RF05 | UC-09 |
| RF03 | UC-10 |
| RF03 | UC-11 |
| RF03 | UC-12 |
| RF14 | UC-13 |
| RF15 | UC-14 |
| RF12 | UC-15 |
| RF09 | UC-16 |
| RF10 | UC-17 |
| RF07 | UC-18 |
| RF03 | UC-19 |


### Descrição dos Casos de Uso

***

| Identificação | UC03 - Pesquisar Jogos |
| --- | --- |
| Função | Permite que o jogador pesquise jogos disponíveis no catálogo em busca do jogo que deseja comprar |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema |
| Pós-condição | |
| Fluxo Principal | 1. O jogador acessa o catálogo de jogos <br/> 2. O jogador clica na barra de pesquisa <br/> 3. O jogador escreve o nome do jogo desejado <br/> 4. O jogador confirma a pesquisa <br/> 5. O sistema consulta o catálogo de jogos em busca do nome pesquisado <br/> 6. O sistema exibe os jogos que correspondem a pesquisa |
| Fluxo Alternativo | • 2a. O jogador navega pelo catalogo de jogos ao invés de usar a barra de pesquisa <br/> • Retorna ao passo 1 do fluxo principal |
| Fluxo de Exceção | • 3a. Se o nome de jogo que o jogador escrever não for encontrado o sistema mostra uma mensagem dizendo que o jogo não foi encontrado <br/> • Retorna ao passo 3 do fluxo principal |


***


| Identificação | UC04 - Adicionar jogo ao carrinho |
| --- | --- |
| Função | Permite que o jogador adicione um jogo ao carrinho |
| Atores | Jogador |
| Pré-condição | • O jogador deve estar logado na plataforma <br/> • O jogo deve estar no catálogo da plataforma |
| Pós-condição | |
| Fluxo Principal | 1. O jogador procura o jogo manualmente no catálogo ou pesquisa o título pela barra de pesquisa. <br/> 2. O jogador seleciona o jogo <br/> 3. Na página do jogo, o jogador seleciona a opção de adicionar o jogo ao carrinho |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 1a. Se o jogo em específico não estiver cadastrado na plataforma, o sistema deve exibir uma mensagem para avisar que o jogo não foi encontrado <br/> • O fluxo retorna para o passo 1 do fluxo principal |

***

| Identificação | UC05 - Visualizar Carrinho |
| --- | --- |
| Função | O jogador pode acessar o carrinho de compras e visualizar o que tem nele. |
| Atores | Jogador |
| Pré-condição | • O jogador deve estar autenticado no sistema <br/> • O jogador deve ter adicionado pelo menos um jogo ao carrinho |
| Pós-condição |  |
| Fluxo Principal | 1. O jogador clica na opção “Carrinho de compras” <br/> 2. O sistema verifica os itens presentes no carrinho <br/> 3. O sistema exibe a lista de jogos adicionados ao carrinho de compras, mostrando o preço de cada um e o preço total do carrinho |
| Fluxo Alternativo |  |
| Fluxo de Exceção | • 2a. Se ocorrer um erro ao verificar os dados do carrinho, o sistema exibe uma mensagem de erro e pede para o jogador tentar novamente <br/> • Retorna ao passo 1 do fluxo principal |

***

| Identificação | UC06 - Pagar jogo |
| --- | --- |
| Função | Permite o jogador realize o pagamento de um jogo desejado |
| Atores | API de Pagamento e Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema <br/> • O jogador precisa ter adicionado o jogo ao carrinho <br/> • O jogador precisa confirmar o carrinho de compras |
| Pós-condição | • O pagamento é processado e registrado <br/> • O jogo é adicionado a biblioteca do jogador <br/> • A compra fica registrada no histórico de compras do jogador |
| Fluxo Principal | 1. O jogador seleciona que deseja comprar o conteúdo do carrinho <br/> 2. O sistema exibe as formas de pagamento (boleto, pix ou crédito) <br/> 3. O jogador escolhe a forma de pagamento PIX <br/> 4. O sistema gera um QR Code para pagamento <br/> 5. O jogador realiza a transferência <br/> 6. O sistema de pagamento externo confirma a compra <br/> 7. O sistema registra o pagamento <br/> 8. O sistema adiciona o jogo á biblioteca do jogador <br/> 9. A compra é registrada no histórico de compras do jogador |
| Fluxo Alternativo | • 3a. O jogador escolhe a forma de pagamento boleto <br/>  • 3b. O sistema gera o boleto e disponibiliza para o jogador <br/> • 3c. O jogador realiza o pagamento no banco <br/> • 3d. Após o tempo de validação do boleto o sistema confirma o pagamento <br/> • Retorna para o passo 8 do fluxo principal <br/> • 3e. O jogador escolhe a forma de pagamento crédito <br/> • 3f. O sistema solicita os dados do cartão <br/> • 3g. O sistema envia os dados ao sistema externo de pagamento <br/> • 3h. O sistema externo de pagamento aprova a transação <br/> • Retorna para o passo 7 do fluxo principal <br/>• 3i. O jogador escolhe a forma de pagamento carteira NightSKY <br/>• 3j. O sistema confirma o pagamento <br/>• 3k. O sistema subtrai o valor da compra na carteira do jogador <br/>• Retorna para o passo 7 do fluxo principal |
| Fluxo de Exceção | • 6a. Se o sistema de pagamento externo estiver indisponível, o sistema exibe uma mensagem informando o jogador e pede para que tente novamente mais tarde <br/> • 6b Se o jogador não possuir saldo o suficiente para realizar a compra, o sistema exibe uma mensagem dizendo que não foi possível <br/> • Retorna para o passo 2 do fluxo principal |

***

| Identificação | UC07 - Trocar Jogos |
| --- | --- |
| Função | Permite a troca de jogos entre amigos dentro da plataforma. |
| Atores | Jogador |
| Pré-condição | • O jogador deve estar autenticado no sistema <br/> • O jogador deve possui o usuário com o qual quer trocar o jogo em sua lista de amigos <br/> • Ambos os jogados devem possuir os jogos que querem trocar em sua biblioteca |
| Pós-condição | • O sistema registra a troca de jogos <br/> • O jogo que o jogador A ofereceu para o jogador B é removido da biblioteca do jogador A e adicionado à biblioteca do jogador B, enquanto que o mesmo ocorre para o jogo proposto pelo jogador B ao jogador A |
| Fluxo Principal | 1. O jogador seleciona a opção de trocar jogo <br/> 2. O sistema exibe a lista de amigos do jogador e pede para ele selecionar o amigo com o qual deseja realizar a troca <br/>  3. O jogador seleciona o amigo <br/> 4. O jogador escolhe o jogo que deseja enviar para o amigo e qual jogo deseja receber <br/> 5. O jogador seleciona para enviar a solicitação <br/> 6. O sistema envia a solicitação para o amigo do jogador <br/> 7. O amigo do jogador aceita a solicitação <br/> 8. O sistema realiza e registra a troca de jogos <br/> 9. O sistema exibe uma mensagem dizendo que a troca foi realizada para ambos usuários. <br/> 10. Os jogos são trocados entre as bibliotecas de ambos usuários |
| Fluxo Alternativo | • 7a. O amigo recusa a proposta de troca e enviar uma nova proposta <br/> • Retorna ao passo 6 do fluxo principal |
| Fluxo de Exceção | • 8a. Se houver um erro ao se conectar com o servidor para realizar a troca o sistema exibe uma mensagem ao jogador que enviou a solicitação dizendo que houve um erro e pedindo para tentar novamente <br/> • Retorna ao passo 4 do fluxo principal |

***

| Identificação | UC08 - Jogar Jogos |
| --- | --- |
| Função | O jogador pode jogar o jogo que ele comprou. |
| Atores | Jogador |
| Pré-condição | • O jogador tem que estar autenticado no sistema <br/> • O jogo tem que pertencer a biblioteca do jogador |
| Pós-condição | |
| Fluxo Principal | 1. O jogador acessa a sua biblioteca de jogos. <br/> 2. O jogador seleciona o jogo que ele deseja jogar e clica nele e aparecera uma tela onde tem o botão de jogar <br/> 3. O jogador tem a opção de clicar no botão jogar <br/> 4. O jogo vai abrir caso o jogador clique em jogar. <br/> 5. O jogador começa a jogar o jogo |
| Fluxo Alternativo | • 3a. Caso o jogador não queira jogar o jogo selecionado ele pode clicar no botão voltar que redireciona o jogador para a biblioteca onde ele pode selecionar o mesmo jogo ou algum outro jogo ele volta <br/> • Retorna ao passo 1 do fluxo principal |
| Fluxo de Exceção | • 4a. Caso ocorra um erro na inicialização do jogo, o sistema exibirá uma mensagem dizendo que ocorreu um erro <br/> • Retorna o passo 2 do fluxo principal |

***

| Identificação | UC09 - Adicionar Amigos |
| --- | --- |
| Função | O jogador pode adicionar outros usuários cadastrados na plataforma |
| Atores | Jogador |
| Pré-condição | • O jogador tem que estar autenticado no sistema. <br/> • O usuário cujo jogador quer adicionar como amigo deve possuir uma conta no sistema |
| Pós-condição | • O jogador passa aparecer na lista de amigos |
| Fluxo Principal | 1. O jogador deve clicar na aba amigos onde ele é redirecionado para uma pagina que aparece a lista de amigos, pedidos de amizades e opção um botão para buscar outros jogadores registrados no sistema <br/> 2. O jogador vai clicar em buscar usuários e vai aparecer um lugar pra ele digitar o nome do jogador que ele deseja adicionar como amigo <br/> 3. O jogador vai digitar o nome do jogador e vai clicar em buscar <br/> 4. Após a busca é só clicar em enviar solicitação de amizade <br/> 5. Caso ocorra tudo certo o jogador adicionado irá aparecer na lista de amigos |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 3a. Caso o jogador digite um nome de jogador que não existe irá aparecer que não existe nenhum jogador com esse nome. <br/>  • 3b. O jogador pode escrever outro nome e realizar a busca novamente. <br/> • Retorna ao passo 3 do fluxo principal do fluxo |

***

| Identificação | UC13 - Avaliar Jogo |
| --- | --- |
| Função | Permite que o jogador faça uma avaliação de um jogo comprado anteriormente |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema <br/> • O jogador precisa possuir o jogo em sua biblioteca <br/>  • O jogador precisa ter inicializado o jogo ao menos uma vez |
| Pós-condição | • A avaliação é registrada no sistema <br/> • A avaliação passa a estar disponível para outros jogadores visualizarem |
| Fluxo principal | 1. O jogador acessa sua biblioteca de jogos <br/> 2. O jogador seleciona o jogo que deseja avaliar <br/> 3. O sistema exibe a pagina do jogo com opção de avaliar <br/> 4. O jogador escolha se a avaliação é negativa ou positiva e escreve sua avaliação <br/> 5. O jogador confirma a avaliação <br/> 6. O sistema registra a avaliação no banco de dados <br/> 7. A avaliação é confirmada e passa a aparecer para outros jogadores |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 5a. Se o jogador não preencher o campo da avaliação, o sistema exibe uma mensagem dizendo que o campo não foi preenchido <br/> • 6a. Se houver falha de conexão com o servidor o registro da avaliação não vai acontecer, o sistema irá exibir uma mensagem de erro e pedir para o jogador tentar novamente <br/> • O fluxo retorna ao passo 3 do fluxo principal |

***

| Identificação | UC14 - Atualizar jogo |
| --- | --- |
| Função | Permite que o desenvolvedor atualize os jogos, tanto para corrigir possíveis bugs e glitches quanto para adicionar novas funcionalidades (features) para os jogadores |
| Atores | Desenvolvedor |
| Pré-condição | • O desenvolvedor deve estar autenticado no sistema. <br/> • O jogo já foi publicado na loja. <br/> • O desenvolvedor está descrito como desenvolvedor do jogo que deseja atualizar na pagina do jogo |
| Pós-condição | • Uma nova build do jogo está publicada, substituindo a versão antiga nas bibliotecas dos jogadores e sendo agora a versão vendida. |
| Fluxo Principal | 1. O desenvolvedor acessa a lista de jogos em que ele está listado como desenvolvedor <br/> 2. O desenvolvedor seleciona o jogo que deseja atualizar <br/> 3. O desenvolvedor seleciona a opção de atualizar jogo <br/> 4. O desenvolvedor publica a versão nova do jogo <br/> 5. O sistema registra a nova versão do jogo e substitui a anterior <br/> 6. A nova versão do jogo passa a ser a disponível na biblioteca dos jogadores e no catálogo de jogos |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 1a. Os servidores da loja estão em manutenção, e por isso o desenvolvedor não consegue enviar à nova build do jogo para substituir a antiga |

***

| Identificação | UC15 - Cadastrar jogo |
| --- | --- |
| Função | Permite que a publisher cadastre um novo jogo na plataforma |
| Atores | Publisher |
| Pré-condição | • A publisher deve estar logada no sistema para realizar o cadastro. <br/> • O jogo a ser adicionado não deve estar cadastrado no sistema |
| Pós-condição | • O sistema salva os dados do jogo registrado no banco de dados. <br/> • O jogo é adicionado no catálogo da plataforma |
| Fluxo Principal | 1. A publisher acessa a funcionalidade “Cadastrar Jogo” <br/> 2. O sistema solicita as informações sobre o jogo e o abre um campo para envio do arquivo (título, descrição, banner, nome dos desenvolvedores ou equipe desenvolvedora, valor). <br/> 3. A publisher confirma o cadastro do jogo. <br/> 4. O sistema realiza a validação dos dados <br/> 5. O sistema salva os dados e adiciona o jogo ao catálogo. <br/> 6. O sistema envia confirmação de cadastro a publisher |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 4a. Se a publisher não preencher todas as informações solicitadas para a realização do cadastro, o sistema exibe uma mensagem informando que o usuário precisa preencher todas as informações e destaca que alguns campos estão vazios <br/> • O fluxo retorna ao passo 2 do fluxo principal. <br/> • 4b. Se a conexão do sistema com o servidor falhar, o sistema exibe uma mensagem indicando que houve erro de conexão. <br/> • O fluxo retorna ao passo 3 do fluxo principal |

***

| Identificação | UC16 - Verificar número de vendas |
| --- | --- |
| Função | Permite que a publisher visualize quantas vezes um determinado jogo foi vendido |
| Atores | Publisher |
| Pré-condição | • A publisher deve estar logada no sistema <br/> • O jogo o qual a publisher deseja visualizar o número de vendas deve estar no catálogo da plataforma. |
| Pós-condição | |
| Fluxo Principal | 1. A publisher procura o jogo desejado manualmente pelo catálogo ou pesquisa o título pela barra de pesquisa <br/> 2. O funcionário da publisher seleciona o jogo, desta forma indo para a página do jogo. <br/> 3. Na página do jogo, a publisher consegue visualizar quantas vezes o jogo foi comprado |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 2a. Se o jogo em específico não estiver cadastrado na plataforma, o sistema deve exibir uma mensagem para avisar que o jogo não foi encontrado. <br/> • O fluxo retorna para o passo 2 do fluxo principal |

***

| Identificação | UC17 - Verificar histórico de compras |
| --- | --- |
| Função | Permite que o jogador visualize todas as operações feitas com relação aos jogos |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema |
| Pós-condição | |
| Fluxo Principal | 1. O jogador acessa o perfil <br/> 2. O jogador seleciona a opção de verificar histórico <br/> 3. O jogador consegue visualizar o histórico de operações realizadas na plataforma |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 3a. Se o jogador não possuir nenhuma operação com relação aos jogos, sejam elas compra ou troca, o sistema fornece uma mensagem de "vazio" <br/> • Retorna ao passo 1 do fluxo principal |

***

| Identificação | UC18 - Adicionar dinheiro na CarteiraNS |
| --- | --- |
| Função | Permite que a o jogador transfira dinheiro da conta bancária para a carteira virtual da plataforma |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema |
| Pós-condição | |
| Fluxo Principal | 1. O jogador acessa seleciona opção carteira na página inicial plataforma <br/> 2. O jogador seleciona ou digita o valor que deseja colocar na carteira <br/> 3. O jogador confirma seleciona a forma de pagamento (pix, boleto ou cartão de crédito) <br/> 4. O jogador confirma a ação |
| Fluxo Alternativo | 1a. O jogador também pode acessar a carteira através da página de perfil do jogador |
| Fluxo de Exceção | • 3a. Caso o jogador selecione a opção cartão de crédito sem possuir um cartão cadastrado na plataforma em seu perfil, ele deve realizar o cadastro do cartão antes de prosseguir com a transferência |