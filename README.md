# Império da Rua

Jogo de navegador no estilo RPG de crime e gangues, com missões, duelos animados, loja rotativa e equipamentos de época das Guerras Mundiais.

O jogo usa `index.html` e duas imagens em `assets/`. Pode ser aberto pelo GitHub Pages ou localmente, desde que a pasta `assets` fique junto do HTML. Não precisa instalar nada nem rodar servidor; o progresso fica salvo no próprio navegador.

Na entrada, escolha nome, país e aparência do personagem. A data de nascimento é opcional e fica apenas neste navegador. A arte do personagem usa um estilo de soldado cartunesco de proporções cabeçudas, com capacetes variados, cores de farda e acessórios visuais como granadas, rádio, mochila e mini drone decorativo. Gênero, cabelo e tom de pele também podem ser personalizados; editar a aparência depois de começar custa 5.000 ouros.

## Como abrir

1. Baixe o projeto completo, incluindo a pasta `assets`.
2. Abra `index.html` no navegador ou acesse o GitHub Pages.

## Como jogar

**Você é um capanga subindo na rua.** Começa como gângster de chapéu fedora e vai trocando de farda conforme sobe de nível e compra equipamento.

### Missões

Único jeito de ganhar XP e subir de nível. A campanha tem 3 capítulos por bairro, com 4 missões conectadas em cada um. Complete-as na ordem e vença o confronto final para concluir o capítulo e abrir o próximo (também é preciso alcançar o nível exigido). Cada missão dá ouro, XP e 2 de honra; missões concluídas podem ser repetidas para ganhar recursos. Os chefes dão ouro, honra e XP de campanha. Cada missão pede uma **defesa exigida** — não basta ter nível alto, é preciso o equipamento certo.

### Duelos

Valem **ouro e honra**, nunca XP. Ganhar dá ouro e honra; perder tira honra e devolve bem pouco ouro. As regras de honra:

- Vencer quem tem **mais** honra que você rende honra extra.
- Perder para quem tem **menos** honra custa honra extra.

Todo duelo **começa com a vida cheia**; não há regeneração passiva de vida. Granadas equipadas têm 10% de chance por ataque do jogador de explodir uma vez no duelo, causando 20% do Ataque total. Drones são mais raros na loja: têm 35% de chance por ataque de disparar uma vez no duelo, causando 45% do Ataque total. Música e efeitos/cliques têm controles de volume separados (0–100) no topo. A música começa após a primeira interação.

### Loja

Mostra **6 itens por vez: 2 armas e 4 equipamentos variados**, sempre de nível que você já alcança. As armas aparecem com ilustrações vetoriais próprias. O botão *Sortear novamente* troca o estoque na hora. Comprar manda o item direto para o inventário.

### Interface

Na aba principal **Interface**, o personagem e o inventário ficam à esquerda; à direita, os itens são separados em **Equipamento** e **Equipamento de combate**. O inventário começa com **10 espaços**; cada espaço extra custa **5.000 ouros**, até o limite de 25. Ao equipar, o item sai do inventário e não ocupa espaço. Arraste-o de volta para um espaço livre para guardá-lo novamente. Você começa com **3 pontos de habilidade** e recebe mais **3 por nível**, para distribuir nessa aba.

Na criação, escolha uma **Especialidade Militar**: **Soldado** (+10% dano, −70% dano recebido), **Sniper** (+50%, −10%), **Engenheiro** (+35%, −25%) ou **Médico** (+20%, −5%). Esses bônus se aplicam nos duelos e aparecem nos status da Interface. A personalização inclui novos penteados, tons de cabelo e uniformes em rosa antigo, vinho, lilás e azul-claro. O atalho **Perfil** foi removido.

### Rank

Três listas lado a lado — **level, ouro e honra** — com oito rivais da cidade e você. Sua linha fica destacada, e os três primeiros lugares ganham medalha.

## Equipamentos

| Categoria | Exemplos |
|---|---|
| Armas (25 + 2 lendárias) | Mauser M/71, Gewehr 98, Luger P08, Mauser C96, Walther P38/PPK, TT-33, Mosin-Nagant, DP-28, PPS-43, MP40, M1 Garand, StG 44 |
| Capacetes | Brodie (1ª Guerra), Capacete de Aço M1, Capacete de Comando (lendário) |
| Coletes | Algodão, Couro, Aço, à Prova de Balas, Balístico de Elite (lendário) |
| Máscaras de gás | MK-1, M2A2, Máscara de Caveira |
| Granadas | Mills, MK 2, Granada de Cabo; 10% de chance de ativar uma vez no duelo e causar 20% do Ataque |
| Drones | Reconhecimento, Assalto, Veterano; bônus de status maiores, raros na loja, 35% de chance de ativar uma vez no duelo e causar 45% do Ataque |
| Coturnos | Amarração, Trincheira, Paraquedista, Assaltos (lendário) |
| Acessórios | Soco-inglês, Relógio de ouro, Charuto, Anel do Padrinho |

**As duas lendárias:** Red 9 de Trincheira (1ª Guerra, nível 40) e PPSh-41 Dourada (2ª Guerra, nível 70). As fardas ganharam correame, cartucheiras, perneiras e silhuetas inspiradas nas referências das duas guerras.

Cada peça **cresce junto com o personagem**: quanto mais alto o seu nível acima do nível exigido, melhores ficam os status. As lendárias escalam mais rápido.

## Atributos

| Atributo | Efeito por ponto |
|---|---|
| Força | +4 de ataque |
| Físico | +15 de vida, ajustado pela função (Soldado +25,5; Sniper +16,5; Engenheiro +18,75; Médico +15,75) |
| Sorte | +0,5% de chance de crítico (máximo 60%) |
| Tenacidade | +0,5% de chance de esquiva (máximo 40%) |

No nível 1, os atributos começam com **10 Força, 10 Físico, 3 Sorte e 3 Tenacidade**, além de **3 pontos de habilidade disponíveis**. Você ganha mais **3 por nível**, até o **nível 1000**. Distribua-os pela aba **Interface**. A função ajusta a vida recebida por ponto de Físico; seus bônus de dano também se aplicam à Força durante os duelos. Os emblemas identificam cada atributo e os status dos itens mostram o nome completo do efeito.

**Energia é infinita** nesta versão: missões e duelos não gastam energia.

## Rivais

Os oito rivais seguem a ordem das guerras:

- **1ª Guerra** (cáqui, capacete Brodie, rifle): Zé Navalha, Tonhão, Dona Cida, Lobo
- **2ª Guerra** (verde-oliva, capacete de aço, submetralhadora): Doutor Sombra, Caveira
- **Comandantes** (capote longo, dragonas e fivela dourada): Baronesa, O Padrinho

Cada um tem marca própria — cicatriz, olhos vermelhos, óculos escuros, máscara, bigode branco.

## Detalhes técnicos

- HTML, CSS e JavaScript puros, sem dependências. Os dois fundos de batalha ficam em `assets/`.
- A tela de criação e o interior do jogo usam fundos diferentes; a interface interna usa a imagem de tanques com camada escura para manter a leitura.
- Personagens, armas e equipamentos usam ilustrações vetoriais SVG feitas em código, com uniformes, capacetes e silhuetas inspirados na 1ª e na 2ª Guerra.
- O combate usa clarões, rastros de projéteis, faíscas e fumaça. A trilha e os efeitos são sintetizados pela Web Audio API, sem arquivos de áudio externos.
- O progresso é salvo no `localStorage` do navegador. Se o estoque da loja estiver ausente ou vazio ao carregar, um novo estoque é gerado automaticamente.

## Próximos passos sugeridos

- Mais efeitos visuais e melhorias para as unidades de drone.
- Mais uniformes, insígnias e cenários de batalha inspirados nas duas guerras.
- Missões com tempo, gangues e PvP de verdade.
- Ajuste fino do balanceamento (preços, dano e XP são um primeiro chute).
