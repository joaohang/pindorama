# Pindorama — protótipo de ganchos (Unity)

Protótipo jogável das mecânicas da especificação v0.3, montado em código
(`GameBootstrap`). Não há arte final: tudo é graybox com sprites sólidos.

## Como abrir e jogar

1. Abra o **Unity Hub** → **Add project from disk** → selecione esta pasta
   (`pindorama`). Use **Unity 6000.6.6f1** (Unity 6).
2. Abra a cena **`Assets/_Project/Scenes/Main.unity`**.
3. Aperte **Play**.

A cena já está no Build Settings. Tudo (chão, paredes, âncoras, blocos, jogador,
câmera, HUD) é criado em tempo de execução pelo `GameBootstrap`.

## Cena Level02 (level design editável)

Há também a cena **`Assets/_Project/Scenes/Level02.unity`**, feita para editar o
level design na mão: plataformas, âncoras, caixas, pits, laser, espinhos e a
Bola Amarela são **objetos reais da hierarquia** (sem `GameBootstrap`).

- Abra `Level02.unity` e dê Play.
- As regras de caixa/pit/laser e as diretrizes de colliders/triggers estão em
  [`LEVEL02.md`](LEVEL02.md).
- As cenas estão no Build Settings, com a `EnemyLab` primeiro.

## Cena EnemyLab (inimigos)

A cena **`Assets/_Project/Scenes/EnemyLab.unity`** valida os inimigos:

- 3 **soldados**: amarelo, QTE azul e QTE vermelho;
- 3 **torretas**: amarela, QTE azul e QTE vermelha;
- `EnemyType` define a interação (`Yellow`, `BlueQte`, `RedQte`);
- `EnemyArchetype` define o corpo (`Soldier`, `Turret`);
- **gancho colorido**: RedQte só aceita gancho vermelho; BlueQte só azul;
  Yellow aceita os dois;
- a torreta dispara rajadas e entra em cooldown;
- o soldado patrulha e causa dano de contato.

O HUD mostra o prompt do QTE/estilingue. Detalhes de design e estados em
[`ENEMIES.md`](ENEMIES.md).

## Documentação

- [`docs/00-INDEX.md`](docs/00-INDEX.md) — índice geral.
- [`docs/GAME_DESIGN_DOCUMENT.md`](docs/GAME_DESIGN_DOCUMENT.md) — documento
  de design, mundo, personagens, narrativa e mecânicas.
- [`docs/GAME_RULES.md`](docs/GAME_RULES.md) — **Mechanics / Rules Spec**:
  regras atuais de movimento, gancho, parede, caixas, laser, bola e inimigos.
- [`docs/TILESET_BRIEF.md`](docs/TILESET_BRIEF.md) — contexto e prompt para
  outra IA montar o tileset.
- [`docs/CHARACTER_BASE_ANALYSIS.md`](docs/CHARACTER_BASE_ANALYSIS.md) — análise
  do personagem do `jogoTeste` como base visual.
- [`docs/SPRITE_SHEET_BRIEF.md`](docs/SPRITE_SHEET_BRIEF.md) — contexto,
  análise do SANABI e prompts para gerar o sprite sheet completo.
- [`docs/PLAYER_ANIMATION_TABLE.md`](docs/PLAYER_ANIMATION_TABLE.md) — tabela
  canônica de animações do jogador e grupos de sprite sheet.
- [`docs/CHARACTER_DESIGN_PROMPT.md`](docs/CHARACTER_DESIGN_PROMPT.md) — prompt
  do sprite sheet do protagonista ciborgue (foice + martelo, sem mãos).
- [`docs/CRAFTPIX_TILESET_ANALYSIS.md`](docs/CRAFTPIX_TILESET_ANALYSIS.md) —
  análise do tileset CraftPix 32×32 e plano de uso no protótipo.
- [`docs/CRAFTPIX_SETUP.md`](docs/CRAFTPIX_SETUP.md) — cena de exemplo e uso da
  Tile Palette do CraftPix.
- [`LEVEL02.md`](LEVEL02.md) — level design da Level02.
- [`ENEMIES.md`](ENEMIES.md) — design do subsistema de inimigos.

## Visual do jogador

O jogador usa o personagem cyberpunk 80×80 importado do projeto
`jogoTeste`:

- `Idle`, `Run` e `Jump` animados;
- poses `Hang1–4` para swing/gancho;
- **wall cling**, **wall climb**, **hurt/morte** e **fall** usam uma pose
  padrão/placeholder até existirem animações específicas;
- o prefab é instanciado no `Start()` do `PlayerController2D`, então no editor
  o visual antigo pode aparecer até dar Play.

Créditos e aviso de licença em
[`Assets/_Project/Art/PlayerCyberpunk/CREDITS.txt`](Assets/_Project/Art/PlayerCyberpunk/CREDITS.txt).

## Controles

| Ação | Teclado/mouse | Gamepad |
|---|---|---|
| Mover | `A` / `D` (ou setas) | stick esquerdo |
| Mirar | mouse | — (mouse) |
| Gancho vermelho | botão esquerdo | `LB` |
| Gancho azul | botão direito | `RB` |
| Pular / soltar ganchos | `Espaço` | `A` |
| Boost de pêndulo | `Shift` | `X` |
| Agarrar parede escalável | automático (contra a parede) | automático |
| Subir/descer na parede | `W`/`S` ou `↑`/`↓` | stick vertical |
| Parede: wall jump | `Espaço` | `A` |
| Soltar parede | `Ctrl` esquerdo | `B` |
| Soltar sem pular | `Ctrl` esquerdo | `B` |
| Inimigo amarelo | segure o botão do gancho, mire e solte | idem |
| QTE azul / vermelho | botão da cor; se o gancho já estiver nessa mão, aperte o outro ou solte o botão | `RB` / `LB` |
| Reset da sala | `R` | — |

## Mecânicas testáveis na sala

- **Corredor de swing:** várias âncoras no teto (barras largas de 2,5 u,
  vermelhas/azuis/neutras) ao longo da sala, mais duas laterais. O gancho
  prende, dá um **puxão inicial limitado** na direção da âncora e permite
  balançar; A/D acelera o pêndulo.
- **Segure para ficar preso:** em âncora de swing, o gancho só continua preso
  enquanto o botão daquela mão estiver **segurado**. Soltar o botão solta o
  gancho na hora, preservando o momentum.
- **Suspensão heroica:** enquanto há um gancho de swing ativo, a gravidade cai
  de 4,5 para 3,4. No brace (2 ganchos) ela vai a zero.
- **Air control:** A/D continuam acelerando no ar e aplicam força tangencial no
  pêndulo; o limite de velocidade no gancho é 26 u/s.
- **Pendulum Boost (Shift):** injeta um impulso **tangencial** de 10 u/s na
  direção do movimento atual (ou do input, se estiver quase parado). Cooldown de
  1,2 s; reseta ao soltar o gancho ou tocar no chão. A corda pisca em branco,
  o trail dispara e a tela dá um flash curto.
- **Salto de gancho:** pendurado, `Espaço` solta a corda e dá um **impulso
  vertical** (preservando o momentum horizontal), como um pulo de balanço.
- **Alcance limitado (8 u):** a âncora alta (dourada, no alto) fica fora do
  alcance parado — é preciso pular para o gancho alcançar.
- **Corda com limite de esticamento** e colisão com o chão: se a corda estica
  demais, a velocidade para fora é cortada; se o jogador ainda encosta no chão,
  o collider continua segurando (não atravessa).
- **Disparo espelhado:** o **primeiro clique dispara na hora**, sem espera.
  Aperte o segundo em até **0,2 s** para ele sair no lado oposto e completar o
  par. A mão que aceita a cor da âncora mirada vai na mira; a outra vai no
  oposto (mira azul → azul na mira e vermelho atrás; mira vermelha → vermelho
  na mira e azul atrás). Segure os dois botões para manter os dois ganchos.
- **Puxável (bloco vermelho/azul):** com **um** gancho preso, o jogador **não
  trava**: continua andando/caindo normalmente. Cada aperto no botão daquela mão
  arrasta o bloco um passo; o botão **nunca solta**. `Espaço`/`Ctrl` solta.
- **Braço (2 ganchos):** quando os **dois** ganchos estão presos, o jogador para
  no ar/chão (gravidade suspensa). É o estado estável para mirar e puxar.
  Soltar um dos ganchos devolve o movimento.
- **Puxão espelhado:** com as duas mãos em puxáveis, aperte os dois botões.
- **Queda:** cair no fundo faz reset. `R` reseta a sala.

## Efeitos visuais

- **Corrente neon:** `LineRenderer` segmentado (textura de elos) + uma segunda
  linha aditiva mais larga para o brilho. Estica em ~0,12 s ao prender e fica
  com uma oscilação senoidal leve.
- **Impacto:** faíscas coloridas + poeira no ponto exato em que o gancho prende.
- **Trail do jogador:** rastro aditivo ligado quando a velocidade passa de
  **12 u/s** (no ar).
- **Speed lines:** linhas radiais em tela cheia quando a velocidade passa de
  **13 u/s**, com intensidade proporcional.
- Tudo é criado em runtime (sem prefabs), então continua “plug and play”.

## Notas técnicas

- O protótipo usa o **Input Manager legado** (`UnityEngine.Input`) para abrir e
  jogar sem instalar pacotes. A especificação pede o **Input System** para o
  jogo final; a troca é só na camada de input (`PlayerController2D` e
  `DualHookController`).
- A câmera é um follow simples (`CameraFollow`), substituível por Cinemachine.
- O HUD é `OnGUI` (sem TextMeshPro) para não exigir pacotes extras.
- Compilação validada em **Unity 6000.6.6f1** (batch mode, sem erros).
