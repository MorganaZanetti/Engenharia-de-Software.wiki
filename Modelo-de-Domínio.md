# Modelagem de Domínio
### FOLHA DE CONTROLE DE REVISÕES
| Número da versão | Data de emissão | Registro de modificações |
| --- | ---| --- |
| 1.02 | 03/10/2025 | Criação de nova regra de negócio: <br/> RN11 – Somente a Publisher que publicou o jogo pode verificar o registro de vendas de tal jogo |

### Diagrama de Domínio
![NightSky_Software](https://github.com/user-attachments/assets/407773b3-76c0-4318-baae-bd25f0d4781b)

***

### Rastreabilidade das Classes Conceituais
| Classe | Atributos | Requisitos Funcionais | Casos de Uso |
| --- | --- | --- | --- |
| Jogador | Nome_jogador, <br/> Email_jogador, <br/> Senha_jogador, <br/> Carteira | RF1, RF2, RF3, RF6, RF8, RF11, RF15 | UC-01, UC-02, UC-09, UC-17, UC-13 |
| Desenvolvedor | Nome_dev, <br/> Email_dev, <br/> Senha_dev | RF1, RF2, RF16  | UC-01, UC-02, UC-14 |
| Publisher | Nome_publisher, <br/> CNPJ, <br/> Email_publisher, <br/> Senha_dev | RF1, RF2, RF10, RF12 | UC-01, UC-02, UC-16 |
| Jogo | Titulo_jogo, <br/> Data_lançamento, <br/> Preço, <br/> Categoria | RF13, RF14 | UC-03, UC-08, UC-15 |
| Biblioteca | Titulo_jogo, <br/> Qtd_jogo | RF14 | UC-08 |
| Historico_compra | Titulo_jogo, <br/> Data_compra, <br/> Tipo_pagamento, Valor_do_jogo | RF11 | UC-17 |
| Avaliação | Titulo_avaliação, <br/> Data_avaliação, <br/> Tipo_avaliação, <br/> Dissertação | RF15 | UC-13 |
| Amigo | Nome_amigo, <br/> Qtd_amigo | RF6, RF7 | UC-09 |
| Carrinho |Titulo_jogo, <br/> Valor_jogo, <br/> Total | RF4 | UC-05, UC-06 |
| Atualização | Versão, <br/> Data_atualização, <br/> Titulo_atualização, <br/> Patch_note | RF16 | UC-14 |
| Compra | Titulo_jogo, <br/> Data_compra, <br/> Tipo_pagamento, <br/> Valor_do_jogo | RF3 | UC-06, UC-10, UC-11, UC-12 |
| Troca | Id_troca, <br/> Jogo_oferecido, <br/> Jogo_requisitado, <br/> Nome_jogador, <br/> Nome_amigo | RF9 | UC-07 |
| Relatório_Vendas | Titulo_jogo, <br/> Valor_do_jogo, <br/> Numero_vendas | RF10 | UC-16 |
| Pagamento | Tipo_pagamento, <br/> Data_pagamento | RF3 | UC-06, UC-10, UC-11, UC-12 |

***

### Relacionamento entre Classes e Regras de Negócio
| Relacionamento | Multiplicidade | Regra de Negócio |
| --- | --- | --- |
| Jogador – Amigo (adiciona) | 0..*  | RN8, RN9 |
| Jogador - Jogo (joga) | 0..* | RN1 |
| Jogador – Histórico_compra (visualiza) | 1 | RN4 |
| Jogador – Biblioteca (acessa) | 1 | RN5 |
| Carrinho – Jogo (contém) | 0..* | --- |
| Desenvolvedor – Atualização (faz) | 0..* | RN10 |
| Publisher – Jogo (publica) | 0..*  | RN3 |
| Pagamento – Historico_compra (gera) | 1 | RN4 |
| Atualização – Jogo (atualiza) | 1 | RN10 |
| Jogador – Avaliação (faz) | 0..* | RN7 |
| Jogo – Avaliação (possui) | 0..*  | RN7 |
| Jogador – Pagamento (efetiva) | 0..* | RN4 |
| Biblioteca – Jogo (possui) | 0..* | RN5 |
| Carrinho – Compra (permite) | 1..* | RN1 |
| Compra – Pagamento (libera) | 1 | RN4 |
| Jogador – Troca (solicita) | 1 | RN5 |
| Amigo – Troca (aceita) | 1 | RN6 |
| Troca – Biblioteca (altera) | 2..2 | RN6 |
| Publisher – Relatório_Vendas (visualiza) | 0..* | RN11 |
| Troca – Historico_Compra (gera) | 1 | RN4 |