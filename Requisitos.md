# Night Sky

### Informações Iniciais
Equipe: 
- Luís Miguel de Almeida Guertas - R.A.: 24.123.040-8
- Lorenzo Colonnese Chiganças - R.A.: 24.223.085-2
- Morgana Rodrigues Zanetti - R.A.: 24.223.010-0
- Orlando Nagrockis Bertholdo - R.A.: 24.223.003-5
- Paulo Gabriel Gonçalves Leme - R.A.: 24.123.075-4

Data: 22/08/2025

### Modelo de Processo de Software
<p align="justify">
Os modelos de processo escolhidos para o projeto serão o modelo cascata e o modelo de integração e configuração. Um sistema de venda e troca de jogos possui requisitos bem definidos, como: cadastro e login de usuários, catálogo de jogos para compra, carrinhos de compras, formas de pagamento, sistema de troca, entre outros. A escolha do modelo cascata se dá por conta de ser possível levantar os requisitos com clareza mesmo antes de começar o desenvolvimento.
Existem diversos outros sistemas de comercio digital, sendo assim ao invés de construir tudo do zero é possível modelar alguns requisitos do sistema a partir de ferramentas já existentes e utilizadas em outros sistemas, por exemplo: carrinho de compras, formas de pagamento, catálogo e modelo do banco de dados. Assim a escolha pelo modelo de integração e configuração ajuda a economizar tempo de desenvolvimento e custo de produção.
</p>

### Stakeholders
| Papel | Interesse no sistema | Expectativa |
| --- | --- | --- |
| Desenvolvedor | Atualizar os jogos | Receber críticas dos usuários, receber sugestões de features para melhorar seu produto |
| Jogador | Comprar, jogar e trocar jogos | Avaliar produtos, vasta biblioteca de jogos disponíveis, segurança de dados, comunicação com suporte da plataforma, preços acessíveis, múltiplas formas de pagamento, interação entre usuários |
| Publisher de jogos | Publicar os jogos criados pelos desenvolvedores | Lucro, espera que os jogos cadastrados sejam recomendados para os usuários |


### Perguntas de Entrevista
| Stakeholder | Pergunta |
| --- | --- |
| Desenvolvedor | Você deseja visualizar a quantidade de vezes que o seu jogo foi comprado? |
| Desenvolvedor | Você deseja adicionar anúncios audiovisuais dos seus jogos em suas respectivas páginas |
| Desenvolvedor | Você deseja ter a opção de excluir um jogo que já foi cadastrado? |
| Desenvolvedor | Você gostaria de poder acessar o histórico e a lista de jogos cadastrados na plataforma? |
| Desenvolvedor / Jogador | Você deseja acionar o suporte técnico por e-mail ou telefone? |
| Jogador | Quais formas de pagamento você gostaria que estivesse disponível? |
| Jogador | Para um sistema de trocas, você gostaria que mais de um jogo possa ser trocado de uma única vez? |
| Jogador | Gostaria de acessar a lista de jogos de uma desenvolvedora específica? |
| Publisher | Qual a porcentagem de lucros que deseja receber por venda? |
| Publisher | Você gostaria de ter a estatística do preço médio por venda? |


### Requisitos Funcionais
* RF1 - O sistema deve permitir o cadastro para o desenvolvedor, jogador e publisher.
* RF2 - O sistema deve permitir o login para o desenvolvedor, jogador e publisher.
* RF3 - O sistema deve permitir o cliente(jogador) a escolher a forma de pagamento a qual deseja utilizar para realizar uma compra.
* RF4 - O sistema deve ter um carrinho de compras, onde o cliente poderá realizar a compra de múltiplos jogos de uma só vez.
* RF5 - O sistema deve permitir o usuário escolher se vai comprar um jogo para si mesmo ou para um amigo adicionado na lista de amigos.
* RF6 - O sistema deve permitir ao jogador adicionar outra pessoa como amigo, desde que esta já esteja cadastrada na plataforma.
* RF7 - O sistema deve possuir uma lista de amigos.
* RF8 - O sistema deve possuir uma carteira para o jogador.
* RF9 - O sistema deve permitir a troca de jogos comprados entre amigos.
* RF10 - O sistema deve permitir a publisher visualizar o número de vendas de seus jogos.
* RF11 - O sistema deve permitir o jogador reembolsar um jogo.
* RF12 - O sistema deve permitir a visualização do histórico de transações.
* RF13 – O Sistema deve permitir a publisher a cadastrar um novo jogo na Plataforma.
* RF14 - O sistema deve permitir que o usuário pesquise jogos dentro da loja digital a partir de palavras-chave inseridas em um campo de busca, retornando uma lista de resultados que contenha o título do jogo ou resultados similares.
* RF15 - O sistema deve permitir o jogador possa jogar os títulos que ele tenha comprado/adicionado à sua biblioteca.
* RF16 - O sistema deve permitir o usuário escrever avaliações dos jogos que comprou.
* RF17 - O sistema deve permitir que o(s) desenvolvedor(es) façam atualizações dos seus jogos.
* RF18 - O sistema deve permitir o jogador efetuar a compra dos jogos através de um dos 3 métodos de pagamento disponíveis, sendo eles: pix, cartão de crédito e boleto.
* RF19 - O sistema deve possuir um prompt para confirmação de compra que apareça para o jogador após preencher todas as informações de compra e o mesmo clicar em "comprar".
* RF20 - O sistema deve permitir que o jogador visualize seu carrinho de compras antes de escolher o método de pagamento.

### Requisitos Não Funcionais
* RNF1 – O sistema deve possuir capacidade inicial de 10.000 usuários simultâneos sem afetar negativamente o desempenho.
* RNF2 – O sistema deve possuir um tempo de resposta no processamento da compra de jogos de 2 segundos e da troca de jogos de 10 segundos.
* RNF3 – O sistema deve possuir criptografia hash para armazenar a senha dos usuários cadastrados.
* RNF4 – O sistema deve possuir verificação para evitar que o mesmo e-mail será cadastrado mais de uma vez.
* RNF5 – O sistema deve estar disponível 24/7(100% dos tempo), com tempo de indisponibilidade máximo de 0.1% ao mês.
* RNF6 – O sistema deve ter um tempo de recuperação em caso de falha de no máximo 1 hora.
* RNF7 – O sistema possibilitar o usuário realizar a compra de um jogo em até 7 cliques a partir do catálogo.
* RNF8 – O sistema deve suportar integrações futuras de APIs diversas para dar suporte às opções de pagamento, sendo elas: pix, cartão de crédito e boleto. 
* RNF9 – O sistema deve funcionar nos navegadores baseados em Chromium, Firefox, Safari.

### Restrições Técnicas
* RT1 – O sistema deve ser desenvolvido em HTML/CSS/JavaScript.
* RT2 – O sistema deve utilizar MongoDB.
* RT3 – O sistema deve rodar em navegador.
* RT4 – O sistema deve ser implementado em JavaScript, sem utilizar outros frameworks como react.

### Regras de Negócio
* RN1 – Um jogo só pode ser comprado uma vez por conta (RF4).
* RN2 – Um e-mail só pode estar vinculado a um e apenas um usuário cadastrado (RF1).
* RN3 – O sistema deve impedir a compra de jogos enquanto o jogador não confirmar a transação (RF19).
* RN4 – Novos jogos só podem ser adicionados ao catalogo pelas publishers (RF12).
* RN5 – Toda transação feita pelo usuário deve ser registrada com data e hora (RF11).
* RN6 – Um usuário só pode realizar a troca de um jogo que ele possui na biblioteca (RF8).
* RN7 – A troca deve ser aceita por ambos usuários para ser realizada (RF8).