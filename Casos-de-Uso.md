### Casos de Uso
Casos de uso são descrições de como os utilizadores (ou outros sistemas) interagem com um sistema para atingir um objetivo, descrevendo uma sequência de ações e um resultado de valor para o utilizador.

> “Um caso de uso descreve como um ator externo interage com o sistema para alcançar um objetivo de negócio.”
> - Booch, Rumbaugh e Jacobson
***

### Diagrama
<img width="629" height="583" alt="diagrama" src="https://github.com/user-attachments/assets/8365dae6-1646-4f22-944f-85b7693f17d0" />



### Tabela de Rastreabilidade: Requisitos vs Casos de Uso
| Requisito | Caso de Uso |
| --- | --- |
| RF01 | UC-01 |
| RF02 | UC-02 |
| RF14 | UC-03 |
| RF04 | UC-04 |
| RF04 | UC-05 |
| RF02 | UC-06 |
| RF09 | UC-07 |
| RF15 | UC-08 |
| RF06 | UC-09 |
| RF02 | UC-10 |
| RF02 | UC-11 |
| RF02 | UC-12 |
| RF16 | UC-13 |
| RF17 | UC-14 |
| RF13 | UC-15 |
| RF10 | UC-16 |


### Descrição dos Casos de Uso
| Identificação | UC03 - Pesquisar Jogos |
| --- | --- |
| Função | Permite que o jogador pesquise jogos disponíveis no catálogo em busca do jogo que deseja comprar |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema |
| Pós-condição | |
| Fluxo Principal | 1. O jogador acessa o catálogo de jogos <br/> 2. O jogador clica na barra de pesquisa <br/> 3. O jogador escreve o nome do jogo desejado <br/> 4. O jogador confirma a pesquisa <br/> 5. O sistema consulta o catálogo de jogos em busca do nome pesquisado <br/> 6. O sistema exibe os jogos que correspondem a pesquisa |
| Fluxo Alternativo | • 2a. O jogador navega pelo catalogo de jogos ao invés de usar a barra de pesquisa <br/> • Retorna ao passo 1 do fluxo principal |
| Fluxo de Exceção | • 3a. Se o nome de jogo que o jogador escrever não for encontrado o sistema mostra uma mensagem dizendo que o jogo não foi encontrado <br/> • Retorna ao passo 3 do fluxo principal |


| Identificação | UC04 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC05 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC04 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC05 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC06 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC07 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC08 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC09 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC13 - Avaliar Jogo |
| --- | --- |
| Função | Permite que o jogador faça uma avaliação de um jogo comprado anteriormente |
| Atores | Jogador |
| Pré-condição | • O jogador precisa estar autenticado no sistema <br/> • O jogador precisa possuir o jogo em sua biblioteca <br/>  • O jogador precisa ter inicializado o jogo ao menos uma vez |
| Pós-condição | • A avaliação é registrada no sistema <br/> • A avaliação passa a estar disponível para outros jogadores visualizarem |
| Fluxo principal | 1. O jogador acessa sua biblioteca de jogos <br/> 2. O jogador seleciona o jogo que deseja avaliar <br/> 3. O sistema exibe a pagina do jogo com opção de avaliar <br/> 4. O jogador escolha se a avaliação é negativa ou positiva e escreve sua avaliação <br/> 5. O jogador confirma a avaliação <br/> 6. O sistema registra a avaliação no banco de dados <br/> 7. A avaliação é confirmada e passa a aparecer para outros jogadores |
| Fluxo Alternativo | |
| Fluxo de Exceção | • 5a. Se o jogador não preencher o campo da avaliação, o sistema exibe uma mensagem dizendo que o campo não foi preenchido <br/> • 6a. Se houver falha de conexão com o servidor o registro da avaliação não vai acontecer, o sistema irá exibir uma mensagem de erro e pedir para o jogador tentar novamente <br/> • O fluxo retorna ao passo 3 do fluxo principal |


| Identificação | UC14 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC15 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |


| Identificação | UC16 - |
| --- | --- |
| Função | |
| Atores | |
| Pré-condição | |
| Pós-condição | |
| Fluxo Principal | |
| Fluxo Alternativo | |
| Fluxo de Exceção | |
