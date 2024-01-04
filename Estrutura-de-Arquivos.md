
## Estrutura de Arquivos
A arquitetura de um projeto é fundamental para o seu sucesso. Ela define a estrutura do projeto e facilita a compreensão do fluxo de trabalho. Uma boa arquitetura permite que os desenvolvedores encontrem facilmente o que precisam e entendam como tudo se encaixa. A seguir, apresentamos a estrutura de arquivos do nosso projeto.

- `./dev`: Contém arquivos auxiliares não utilizados pelo servidor.
- `./pkg`: Este é um diretório principal que contém vários subdiretórios e arquivos relacionados a diferentes aspectos do jogo/servidor.
   - `./pkg/items`: Inclui itens usados no jogo, categorizados em vários tipos como jogos, champspawn, itens destrutíveis, armadilhas, quadros de avisos, etc. Cada categoria tem seus próprios subdiretórios para tipos de itens específicos ou scripts relacionados.
   - `./pkg/systems`: Contém diferentes sistemas usados no jogo, como criação de personagens, sistemas de loot, crafting e mais. Cada sistema está organizado em seu próprio subdiretório.
   - `./pkg/utils`: Contém scripts e arquivos de utilidade que auxiliam em várias funcionalidades como gumps, controles, coordenadas, etc.
   - `./pkg/commands`: Consiste em diferentes comandos categorizados por função do usuário (jogador, vidente, administrador, etc.).
   - `./pkg/multis`: Contém arquivos relacionados a estruturas multi-objetos como casas ou barcos.
   - `./pkg/skills`: Contém arquivos e scripts relacionados a várias habilidades do jogador no jogo.
   - Outros diretórios de itens específicos como montarias, comida, etc., cada um com sua própria estrutura e potencialmente contendo comandos, configurações e arquivos de inclusão.
   - `./pkg/mobiles`: Inclui scripts e arquivos relacionados a mobiles (NPCs, criaturas) no jogo, categorizados por sua funcionalidade.
- `./scripts`: Contém vários scripts POL-CORE usados no projeto, possivelmente incluindo funcionalidades principais, módulos e outros scripts diversos.
- `./regions`: Contém vários scripts de configuração POL-CORE para dados específicos de região.
- `./config`: Contém várias configurações globais POL-CORE para o servidor.
- `./node_service`: Contém scripts NodeJS para gerenciamento do servidor.