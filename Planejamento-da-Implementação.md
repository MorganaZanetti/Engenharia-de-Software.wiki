## Planejamento Ágil

### Product Backlog
| ID | Descrição da Histórias |
| --- | --- |
| HU1 | Como jogador, desenvolvedor, publisher, quero realizar o cadastro da minha conta no sistema para poder navegar pela plataforma NightSKY |
| HU2 | Como jogador, desenvolvedor, publisher, quero realizar o login na minha conta para poder utilizar as funcionalidades da plataforma NightSKY |
| HU3 | Como jogador, quero adicionar jogos na minha biblioteca pessoal, para que eu possa visualizá-los e trocá-los com outros jogadores |
| HU4 | Como jogador, quero ter à disposição um carrinho de compras para efetuar a compra de múltiplos jogos de uma só vez |
| HU5 | Como jogador, quero adicionar outro jogador a minha lista de amigos para poder me conectar com novos jogadores |
| HU6 | Como jogador, quero possuir uma lista de amigos para que eu possa verificar quais pessoas aceitaram minha solicitação de amizade |
| HU7 | Como jogador quero poder depositar dinheiro na carteira do jogador para facilitar a compra dos jogos |
| HU8 | Como jogador espero poder realizar a troca de jogos para ter a oportunidade de jogar jogos novos sem gastar mais dinheiro na plataforma |
| HU9 | Como publisher quero poder ver o número de vendas dos meus jogos, para saber se estão tendo bom desempenho na loja, e se devo alterar meus preços para conseguir mais vendas |
| HU10 | Como jogador, quero poder acessar meu histórico de transações para visualizá-lo e compreender em detalhes minhas despesas |
| HU11 | Como publisher, quero poder cadastrar novos jogos em meu nome para que os jogadores possam visualiza-lo no catalogo. |
| HU12 | Como jogador, quero poder usar a barra de pesquisa para pesquisar o nome do jogo que desejo para assim poder encontrar o jogo que desejo de forma rápida e fácil |
| HU13 | Como jogador quero conseguir jogar os jogos que comprei, que estão em minha biblioteca |
| HU14 | Como jogador espero poder avaliar os jogos que comprei para minha conta a fim de ajudar com o ecossistema existente entre jogadores e publisher |
| HU15 | Como desenvolvedor quero poder atualizar os jogos para poder corrigir bugs e adicionar features à eles |

***

### Priorização MOSCOW
| ID | História de Usuário | Categoria MOSCOW | Justificativa da Prioridade | Dependências |
| --- | --- | --- | --- | --- |
| HU1 | Como jogador, desenvolvedor, publisher, quero realizar o cadastro da minha conta no sistema para poder navegar pelo NightSKY | Deve ter | É essencial para acessar as funcionalidades do sistema | --- |
| HU2 | Como jogador, desenvolvedor, publisher, quero realizar o login na minha conta para poder utilizar as funcionalidades da plataforma NightSKY | Deve ter | É essencial para acessar as funcionalidades do sistema | HU1 |
| HU3 |  Como jogador, quero adicionar jogos na minha biblioteca pessoal, para que eu possa visualizá-los e trocá-los com outros jogadores | Deve ter | É o propósito principal do produto, é necessário para demonstrar a biblioteca pessoal e realizar a troca de jogos. | HU2 |
| HU4 | Como jogador, quero ter à disposição um carrinho de compras para efetuar a compra de múltiplos jogos de uma só vez | Poderia ter | Desejavel, pois o jogador consegue adicionar múltiplos jogos à sua biblioteca com o carrinho, mas não urgente. Pode ser adicionado no futuro. | HU2, HU3 |
| HU5 | Como jogador, quero adicionar outro jogador a minha lista de amigos para poder me conectar com novos jogadores | Deve ter | Essencial, pois sem essa funcionalidade, é impossível realizar trocas de jogos | HU2 |
| HU6 | Como jogador, quero possuir uma lista de amigos para que eu possa verificar quais pessoas aceitaram minha solicitação de amizade | Deve ter | Essencial, pois sem essa funcionalidade, é impossível realizar trocas de jogos | HU2, HU5 |
| HU7 | Como jogador quero poder depositar dinheiro na carteira do jogador para facilitar a compra dos jogos e para jogar os jogos | Deveria ter | Importante para poder adicionar jogos à biblioteca | HU2 |
| HU8 | Como jogador espero poder realizar a troca de jogos para ter a oportunidade de jogar jogos novos sem gastar mais dinheiro na plataforma | Deve ter | Essencial pois é a principal função (e diferencial) da aplicação | HU2, HU6, HU5 |
| HU9 | Como publisher quero poder ver o número de vendas dos meus jogos, para saber se estão tendo bom desempenho na loja, e se devo alterar meus preços para conseguir mais vendas | Poderia ter | Desejável, pois a publisher pode desejar saber as informações comerciais a respeito de seus jogos publicados | HU2, HU11 |
| HU10 | Como jogador, quero poder acessar meu histórico de transações para visualizá-lo e compreender em detalhes minhas despesas | Poderia ter  | Desejável, pois o jogador pode desejar saber quanto ele gastou | HU2, HU3 |
| HU11 | Como publisher, quero poder cadastrar novos jogos em meu nome para que os jogadores possam visualiza-lo no catalogo. | Deve ter | Essencial para que novo jogos possam ser adicionados ao catalogo. | HU2 |
| HU12 | Como jogador, quero poder usar a barra de pesquisa para pesquisar o nome do jogo que desejo para assim poder encontrar o jogo que desejo de forma rápida e fácil | Não terá agora | Não é necessário para a primeira versão, o jogador pode navegar apenas pelo catálogo | HU2, HU11 |
| HU13 | Como jogador quero conseguir jogar os jogos que comprei, que estão em minha biblioteca | Deveria ter | Importante pois, por mais que, em uma aplicação real seja essencial, trata-se da parte mais complexa a respeito da aplicação, visto que dependeria do desenvolvimento de um jogo real | HU2, HU3 |
| HU14 | Como jogador espero poder avaliar os jogos que comprei para minha conta a fim de ajudar com o ecossistema existente entre jogadores e publisher | Não terá agora | Fora do escopo atual, pois não afeta o sistema de trocas | HU2, HU3 |
| HU15 | Como desenvolvedor quero poder atualizar os jogos para poder corrigir bugs e adicionar features à eles | Deveria ter | Importante, pois permitirá ao desenvolvedor corrigir bugs, e adicionar features aos jogos | HU2 |

***

### Definição do MVP
| ID | História de Usuário | Tarefas Técnicas |
| --- | --- | --- |
| HU1 | Como jogador, desenvolvedor, publisher, quero realizar o cadastro da minha conta no sistema para poder navegar pela plataforma NightSKY | ● Criar formulário de cadastro de usuário (frontend) <br> ● Criar endpoint para cadastro de usuário no sistema <br> ● Armazenar informações do usuário <br> ● Mensagem de cadastro concluído |
| HU2 | Como jogador, desenvolvedor, publisher, quero realizar o login na minha conta para poder utilizar as funcionalidades da plataforma NightSKY | ● Criar formulario de login de usuário (frontend) <br> ● Busca informações do usuário no banco de dados <br> ● Mensagem de login efetuado com sucesso |
| HU3 | Como jogador, quero adicionar jogos na minha biblioteca pessoal, para que eu possa visualizá-los e trocá-los com outros jogadores | ● Mostrar página do jogo com botão "Adicionar a biblioteca" (frontend) <br> ● Ao clicar no botão o sistema salva os dados do jogo na biblioteca vinculada a esse jogador no banco de dados <br> ● Exibe a biblioteca com o novo jogo adicionado (frontend) |
| HU5 | Como jogador, quero adicionar outro jogador a minha lista de amigos para poder me conectar com novos jogadores | ● Mostrar barra de pesquisa para procurar o jogador que deseja adicionar como amigo (frontend) <br> ● Verifica se o jogador está cadastrado no sistema (backend) <br> ● O sistema envia solicitação de amizade para o outro jogador |
| HU6 | Como jogador, quero possuir uma lista de amigos para que eu possa verificar quais pessoas aceitaram minha solicitação de amizade | ● Procura no banco de dados os amigos desse jogador <br> ● Mostra uma lista que mostra os amigos adicionados (frontend) |
| HU8 | Como jogador espero poder realizar a troca de jogos para ter a oportunidade de jogar jogos novos sem gastar mais dinheiro na plataforma | ● Criar pequeno menu dentro da lista de amigos para enviar proposta de troca como jogador 1 para o jogador 2 (frontend) <br> ● Criar endpoint para propostas de trocas no sistema (backend) <br> ● Armazenar proposta de troca no banco de dados <br> ● Atualizar número de propostas de troca enviadas para o jogador 2 (backend) <br> ● Mostrar a notificação no menu de amigos que há uma nova proposta de troca (frontend) <br> ● Disponibilizar botões na lista de amigos para aceitar ou rejeitar a proposta de troca (frontend) <br> ● Efetivar a troca (ou não) dos jogos baseado no botão que o jogador 2 apertou (backend) |
| HU11 | Como publisher, quero poder cadastrar novos jogos em meu nome para que os jogadores possam visualiza-lo no catalogo | ● Criar formulaŕio de registro do jogo (frontend) <br> ● Criar endpoint para cadastro de jogo no sistema(backend) <br> ● Armazenar informações do jogo no banco de dados |

***

### Critérios de Aceite
| ID | História de Usuário (do MVP)  | Critério de Aceite (cenário feliz) |
| --- | --- | --- |
| HU1 | Como jogador, desenvolvedor, publisher, quero realizar o cadastro da minha conta no sistema para poder navegar pela plataforma NightSKY |Cenário: Cadastro bem sucedido de um usuário <br> Dado que o usuário acessa a página de cadastro <br> Quando ele informa os dados necessários como: nome, email, senha e clica no botão “cadastrar”. <br> Então o sistema deve registrar os dados do usuário e encaminhar o jogador para a pagina de catalogo.|
| HU2 | Como jogador, desenvolvedor, publisher, quero realizar o login na minha conta para poder utilizar as funcionalidades da plataforma NightSKY | Cenário: Login bem sucedido de um usuário <br> Dado que o usuário acessa a página de login <br> Quando ele informa os dados necessários como: e-mail, senha; e clica no botão “logar”. <br> Então o sistema efetua o login com os dados do usuário presentes no banco de dados e encaminha o jogador para a pagina de catalogo. |
| HU3 | Como jogador, quero adicionar jogos na minha biblioteca pessoal, para que eu possa visualizá-los e trocá-los com outros jogadores | Cenário: Jogo adicionado a biblioteca <br> Dado que o jogador acessou a pagina do jogo através do catalogo <br> Quando ele clica no botão "Adicionar a biblioteca" <br> Então o sistema registra os dados do jogo na biblioteca vinculada a essa jogador no banco de dados e encaminha o jogador para a biblioteca que já conterá o novo jogo. |
| HU5 | Como jogador, quero adicionar outro jogador a minha lista de amigos para poder me conectar com novos jogadores | Cenário: O jogador 1 enviou um pedido de amizade para o jogador 2, e o jogador 2 aceitou o pedido. <br> Dado que o jogador 1 enviou solicitação de amizade para jogador 2 <br> Quando o jogador 2 entrar em sua lista de amigos e clicar em "Solicitações de amizade" e aceitar o pedido de amizade de jogador 1 <br> Então o sistema irá atualizar a lista de amigos do jogador 1 para colocar a solicitação de amizade como aceita e mostrar o jogador 2 em sua lista de amigo.|
| HU6 | Como jogador, quero possuir uma lista de amigos para que eu possa verificar quais pessoas aceitaram minha solicitação de amizade | Cenário: O jogador verifica sua lista de amigos <br> Dado que o jogador acesse sua lista de amizades <br> Quando ele possuir solicitações de amizade aceitas <br> Então o sistema deve mostrar as solicitações aceitas como amigos do jogador. |
| HU8 | Como jogador espero poder realizar a troca de jogos para ter a oportunidade de jogar jogos novos sem gastar mais dinheiro na plataforma | Cenário: O jogador 1 envia uma solicitação de troca ao Jogador 2 e o Jogador 2 aceitou o pedido. <br> Dado que o jogador 1 envie um pedido de troca ao Jogador 2 através de sua lista de amigos <br> Quando o Jogador 2 ir na lista de amigos e clicar em "Solicitações de troca" e aceitar o pedido de troca do Jogador 1 <br> Então o sistema deve salvar que o pedido de troca foi aceito e atualizar a biblioteca de ambos jogadores com os jogos trocados | 
| HU11 | Como publisher, quero poder cadastrar novos jogos em meu nome para que os jogadores possam visualiza-lo no catalogo | Cenário: Cadastro bem sucedido de um jogo <br> Dado que a publisher acesse a pagina de "Gerenciar Jogos" e clique em "Cadastrar novo jogo" <br> Quando ele informar os dados necessário como: nome do jogo, descrição, desenvolvedor, categoria, imagem(URL) e preço; e clique em "Cadastrar jogo" <br> Então o sistema deve registrar os dados do novo jogo e disponibiliza-lo para visualização no catalogo|
