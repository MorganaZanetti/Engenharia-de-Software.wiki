## FOLHA DE CONTROLE DE REVISÕES
| Número da versão | Data de emissão | Registro de modificações |
| --- | ---| --- |
| 1.02 | 03/10/2025 | Criação de nova regra de negócio: <br/> RN11 – Somente a Publisher que publicou o jogo pode verificar o registro de vendas de tal jogo |

### Diagrama de Domínio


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

