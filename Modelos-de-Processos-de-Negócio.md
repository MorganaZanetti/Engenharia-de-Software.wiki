# Modelos de Processos de Negócio

<p align="justify">
Os modelos de processo escolhidos para o projeto serão o modelo cascata e o modelo de integração e configuração. Um sistema de venda e troca de jogos possui requisitos bem definidos, como: cadastro e login de usuários, catálogo de jogos para compra, carrinhos de compras, formas de pagamento, sistema de troca, entre outros. A escolha do modelo cascata se dá por conta de ser possível levantar os requisitos com clareza mesmo antes de começar o desenvolvimento.
Existem diversos outros sistemas de comercio digital, sendo assim ao invés de construir tudo do zero é possível modelar alguns requisitos do sistema a partir de ferramentas já existentes e utilizadas em outros sistemas, por exemplo: carrinho de compras, formas de pagamento, catálogo e modelo do banco de dados. Assim a escolha pelo modelo de integração e configuração ajuda a economizar tempo de desenvolvimento e custo de produção.
</p>

***

### Folha de Controle de Revisões
| Número da versão | Data de emissão | Registro de modificações |
| --- | --- | --- |
| 1.1 | 20/09/2025 | Adicionadas novas regras de negócio: <br/> • RN7 - O jogador só pode avaliar um jogo que ele possuir em sua biblioteca <br/> • RN8 - O jogador só pode enviar solicitação de amizade para outro jogador cadastrado <br/> • RN9 – O jogador não pode enviar múltiplas solicitações de amizade para um outro mesmo jogador <br/> • RN10 - Somente o desenvolvedor cujo nome foi vinculado ao jogo pela publisher pode atualizar os arquivos desse jogo |

***

### Lista de Processos de Negócio
| Tipo de processo | Descrição |
| --- | --- |
| Avaliar jogos | O jogador pode publicar uma avaliação de um jogo que ele possua em sua biblioteca |
| Adicionar amigos | O jogador pode enviar uma solicitação de amizade para outro jogador cadastrado no sistema, que em retorno pode aceitar ou recusar |
| Trocar jogos | O jogador pode trocar jogos com outro jogador que esteja em sua lista de amizades. O jogador seleciona um jogo em sua biblioteca e um jogo na biblioteca do outro jogador e envia a solicitação de troca |
| Atualizar jogo | O desenvolvedor pode escolher um jogo que uma Publisher tenha cadastrado em seu nome e pode descarregar um novo arquivo atualizado dos jogos, assim substituindo o arquivo antigo |
| Comprar jogo | O jogador pode adicionar jogos ao carrinho e então comprá-los, tendo três formas de pagamento possíveis: crédito, boleto e pix |

***

### Modelagem de Processos de Negócio
#### Processo: Trocar jogos
<img width="1277" height="576" alt="image" src="https://github.com/user-attachments/assets/efea32c4-6fec-4e52-9945-8d28f3a3065f" />

#### Processo: Atualizar jogo
<img width="1306" height="363" alt="image" src="https://github.com/user-attachments/assets/7bd5780d-1f00-4803-bdf6-79dbc22a8222" />

#### Processo: Avaliar jogo
<img width="1304" height="283" alt="image" src="https://github.com/user-attachments/assets/eb959ec0-02ea-42c1-92d6-cd06f80f7f5d" />

#### Processo: Adicionar amigos
<img width="1378" height="349" alt="image" src="https://github.com/user-attachments/assets/6c4fe606-9e9e-4ec7-a97b-031d6f91758f" />

#### Processo: Comprar jogo
<img width="1378" height="421" alt="image" src="https://github.com/user-attachments/assets/f1e0d044-38e0-4c8c-ae8b-b89545bd3d24" />

***

### Processos de Negócio vs Casos de Uso
| Processo | Casos de Uso |
| --- | --- |
| Avaliar jogo | UC-02, UC-13 |
| Comprar jogo | UC-02, UC-03, UC-04, UC05, UC-06 |
| Adicionar amigo | UC-02, UC-09 |
| Atualizar jogo | UC-02, UC-14 |
| Trocar jogo | UC-02, UC-07 |

### Processo Vs Regras de Negócio
| Processo | Regras de Negócio|
| --- | --- |
| Avaliar jogo | RN7 |
| Comprar jogo | RN1, RN4 |
| Adicionar amigo | RN8, RN9 |
| Atualizar jogo | RN10 |
| Trocar jogo | RN5, RN6 |