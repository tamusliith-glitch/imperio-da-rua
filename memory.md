# Project memory — Império da Rua

## Estado atual

- Jogo de navegador de crime/RPG, inspirado em Goodgame Gangster e Hero Zero.
- `index.html` é o núcleo do jogo (HTML + CSS + JavaScript puros), com dois fundos de batalha em `assets/`. Sem dependências ou build.
- Repositório: https://github.com/tamusliith/imperio-da-rua
- Jogo online (GitHub Pages): https://tamusliith.github.io/imperio-da-rua/
- Progresso salvo no `localStorage` do navegador (`imperio-da-rua-v3`).
- Idioma: pt-BR na interface e na comunicação.

> O esqueleto antigo em Vite + React + Tailwind (arquivos `src/Game.tsx`, telas soltas) foi abandonado. O jogo vivo é o arquivo HTML único. Os arquivos do Bolt que restaram são só referência histórica.

## Loop principal

- **Missões** são o único caminho de XP e de subida de nível. Dão ouro, XP e 2 de honra.
- Campanha: 3 capítulos/bairros, cada um com 4 missões sequenciais e um chefe final. Missões concluídas podem ser repetidas; chefe vencido libera o capítulo seguinte junto com o requisito de nível. Chefes dão XP de campanha, ouro e 2 de honra; saves antigos migram para a sequência conforme o nível.
- **Duelos** dão ouro e honra, **nunca XP**. Todo duelo começa com a vida cheia.
- Equipamento de combate inclui arma, granada e drone. Cada granada tem 10% de chance por ataque do jogador de ativar uma vez no duelo, causando 20% do Ataque total; drones, raros na loja, têm 35% e causam 45%. Ativações não são usadas em missões de chefe.
- Nível vai de **1 a 1000**, com 3 pontos de atributo por nível e 3 pontos disponíveis no nível inicial.

## Regras numéricas

- **Energia infinita** (`INF_ENERGY = true`): missões e duelos não gastam energia. A barra mostra ∞.
- Vida não regenera passivamente; todos os duelos começam com vida cheia e não há bloqueio por vida baixa.
- **Honra nos duelos**: vencer quem tem mais honra rende bônus proporcional à diferença; perder para quem tem menos custa honra extra.
- **Atributos**: Força (+4 ataque/pt), Físico (+15 vida/pt × [1 + redução de dano da função]), Sorte (+0,5% crítico/pt, máx. 60%) e Tenacidade (+0,5% esquiva/pt, máx. 40%). Início: 10 Força, 10 Físico, 3 Sorte, 3 Tenacidade e 3 pontos disponíveis. Crítico = +70% de dano; esquiva = dano zero.
- Missões exigem **defesa mínima** (o antigo "Poder" foi removido).
- Derrota em duelo: perde 10% do ouro e recebe bem pouco.

## Equipamentos

- 7 categorias: arma, capacete, colete, máscara de gás, granadas, coturnos, acessório.
- 38 itens, incluindo as duas **lendárias** e três drones de combate: Red 9 de Trincheira (1ª Guerra, nv 40) e PPSh-41 Dourada (2ª Guerra, nv 70).
- Cada item tem **crescimento por nível** (`g` no código): quanto mais alto o nível acima do exigido, melhores os status. Lendárias escalam mais rápido.
- **Loja**: 6 vagas sorteadas entre todos os tipos, limitado a 2 do mesmo tipo por rodada. Botão de sortear **sem espera** (`INF_SHOP = true`). O prazo de 24 h continua no código, desligado.
- Granadas aparecem como equipamento comum; drones recebem peso de sorteio reduzido (`shopWeight`) para serem bem mais raros.
- Comprar manda o item **direto para o inventário** — não equipa sozinho.
- **Equipar é por arrastar**: arrasta o item do inventário até o slot correspondente. Slot de categoria errada recusa.
- Slots mostram o desenho do item (igual ao da loja) e o nome pequeno embaixo.

## Telas

- **Interface** (tela inicial): card do personagem com vida e atributos, inventário de 25 espaços, 7 slots de equipamento.
- Emblemas distinguem Força, Físico, Tenacidade e Sorte; itens mostram os nomes completos dos bônus de ataque, defesa, vida, crítico e esquiva.
- **Missões**, **Duelos**, **Loja**, **Rank**, **Perfil**, **Diversos**.
- **Rank**: três listas (level, ouro, honra) com 8 rivais fictícios + o jogador, ordenadas e com as três primeiras posições em medalha.

## Combate

- Turnos alternados, **2 segundos de espera** entre ataques (`ATTACK_DELAY = 2000`).
- Cenário de batalha usa a imagem de tanques enviada pelo usuário, com prédios, poste e névoa em sobreposição. Dois painéis laterais com nome, nível, barra de vida, retrato e tabela de status.
- A tela de criação usa `battle-front.png`; o interior do jogo usa fundo distinto `battle-tanks.png`, com painel translúcido.
- Animação: braço sobe para mirar, clarão no cano, recuo, projétil cruzando a tela, impacto com sangue, esquiva com salto, crítico em dourado e tremor de tela.
- Tela final com faixa Vitória/Derrota, ouro, honra e vida restante.
- Botão **Pular** para acelerar a animação; música de marcha e efeitos com controle de volume 0–100 no topo.

## Som

- Música original sintetizada pela **Web Audio API** após a primeira interação; inclui marcha instrumental em loop e efeitos de combate.
- Música e efeitos/cliques têm volumes independentes de 0–100, persistidos em `localStorage`.

## Arte

- Personagens: pixel art em grade, montada com divs. Soldados de corpo inteiro com capote, botões duplos, talabarte cruzado, cinto com fivela, bolsas laterais e botas de cano alto.
- Rivais 0–3: farda da 1ª Guerra (cáqui, capacete Brodie, rifle). 4–5: 2ª Guerra (verde-oliva, capacete de aço, submetralhadora). 6–7: comandantes, com capote longo, dragonas e fivela dourada.
- Cada rival tem marca própria (cicatriz, olhos vermelhos, óculos escuros, máscara, bigode branco, cabelo).
- Jogador começa de gângster (chapéu fedora) e troca de farda pelo nível e pela arma equipada.
- Armas e equipamentos desenhados em CSS, com peças visíveis (coronha, cano, carregador, gatilho, mira). A arma equipada aparece na mão durante a luta, mas não nos retratos nem na prévia.
- Os fundos `assets/battle-front.png` e `assets/battle-tanks.png` são imagens de batalha fornecidas pelo usuário.
- A ferramenta de geração de imagem não está no plano do usuário — retratos ilustrados não são possíveis por ora.

## Decisões e armadilhas conhecidas

- Resultado de luta e de missão é calculado **antes** de gravar o estado, nunca dentro do `setState`.
- Ao alterar assets, manter a pasta `assets` e seus caminhos relativos para o fundo funcionar no Pages.
- Erro cometido uma vez: escrever texto de marcação no lugar do código do jogo, e apagar o arquivo original do repositório.

## Pendências

- Mais efeitos visuais e melhorias para as unidades de drone.
- Melhorar a arte dos personagens, guiado por descrição escrita do usuário.
- Balanceamento (preços, dano, XP, honra) ainda é um primeiro chute, sem teste de jogo longo.
- Sem PvP real, gangues ou servidor — o rank usa rivais fictícios.
