# Pindorama — Tabela de animações do jogador

**Uso:** referência canônica para o sprite sheet do protagonista gerado em outra
IA.  
**Personagem:** O Primeiro / Inimigo Nº 1.  
**Estado:** pré-produção; o protótipo atual usa placeholders de Idle/Run/Jump/
Hang.

> **Regra principal:** o personagem **não tem mãos**. O braço esquerdo termina
> na **foice vermelha**; o braço direito termina no **martelo magnético ciano**.
> As duas ferramentas também são os lançadores dos ganchos. Não desenhar mãos,
> dedos, palmas ou pulsos humanos.

---

## 1. Especificação técnica

| Item | Valor |
|---|---|
| Célula | **80×80 px** |
| PPU | **100** |
| Personagem visível | ~23×58 px no Idle |
| Direção | **facing right** em todos os frames; o jogo espelha em X |
| Pivô | **center (0.5, 0.5)** |
| Baseline | pés ~4 px acima da borda inferior |
| Padding | **2 px transparentes** entre células |
| Fundo | transparente |
| Filtro | Point |
| Compressão | None |
| FPS | 8–12 fps (run 12; parede 8; gancho 10) |
| Tamanho da sheet | **8 colunas** |
| Corda/VFX | **não desenhar**; o motor desenha |
| Sombra/cenário/UI/texto | **não desenhar** |
| Armas | sempre visíveis: foice vermelha + martelo ciano |
| Mãos | **nenhuma** |

Entregar um `manifest.csv` com:

```text
animation,frame,column,row,fps,loop,pivot_x,pivot_y,muzzle_red_x,muzzle_red_y,muzzle_cyan_x,muzzle_cyan_y,notes
```

Os marcadores `muzzle_*` são as pontas das ferramentas de onde a corda sai, em
pixels locais de 0–80.

---

## 2. Prioridades

| Código | Significado |
|---|---|
| **P0** | necessário para a jogabilidade atual |
| **P1** | inimigos, combate e interações |
| **P2** | polimento |

**Total:** 109 frames.  
**P0:** 75 frames.  
**P1:** 28 frames.  
**P2:** 6 frames.

---

## 3. Tabela mestra

| # | Categoria | Animação / pose | Quando toca | Frames | Loop | FPS | Prioridade | Observações |
|---:|---|---|---|---:|---|---:|---|---|
| 01 | Locomoção | Idle | parado, no chão | 4 | sim | 8 | P0 | respiração sutil; ferramentas abaixadas |
| 02 | Locomoção | Run | correndo | 8 | sim | 12 | P0 | passada ampla; foice atrás, martelo compensando |
| 03 | Locomoção | Skid / stop | freando | 2 | não | 10 | P1 | inclinação lateral; pé de pivô |
| 04 | Locomoção | Turn | virando de direção | 2 | não | 10 | P2 | pode ser espelhado do Run |
| 05 | Locomoção | Jump anticipation | antes de pular | 1 | não | 12 | P0 | compressão curta |
| 06 | Locomoção | Jump rise | subindo | 2 | não | 12 | P0 | ferramentas acompanham o corpo |
| 07 | Locomoção | Jump apex | auge do pulo | 1 | não | 8 | P0 | corpo estendido, pernas recolhidas |
| 08 | Locomoção | Fall | caindo | 2 | sim | 8 | P0 | pernas abertas, ferramentas equilibrando |
| 09 | Locomoção | Land | aterrissando | 2 | não | 12 | P0 | absorção curta; sem frame de dano |
| 10 | Parede | Wall cling | grudado na parede | 2 | sim | 6 | P0 | **sem mãos**: antebraços/ferramentas encostam |
| 11 | Parede | Wall climb up | subindo parede | 6 | sim | 8 | P0 | alternância diagonal entre ferramenta e pé |
| 12 | Parede | Wall climb down | descendo parede | 6 | sim | 8 | P0 | joelhos dobrados, controle |
| 13 | Parede | Wall jump | saltando da parede | 3 | não | 12 | P0 | compressão, impulso, saída |
| 14 | Gancho | Aim red forward | mirando vermelho à frente | 1 | não | 10 | P0 | foice aponta; martelo equilibra |
| 15 | Gancho | Aim red up | mirando vermelho para cima | 1 | não | 10 | P0 | tronco inclina para trás |
| 16 | Gancho | Aim red down | mirando vermelho para baixo | 1 | não | 10 | P0 | quadril recua |
| 17 | Gancho | Aim red diagonal up | vermelho 45° acima | 1 | não | 10 | P0 | direção intermediária |
| 18 | Gancho | Aim red diagonal down | vermelho 45° abaixo | 1 | não | 10 | P0 | direção intermediária |
| 19 | Gancho | Aim cyan forward | mirando ciano à frente | 1 | não | 10 | P0 | martelo aponta; foice equilibra |
| 20 | Gancho | Aim cyan up | mirando ciano para cima | 1 | não | 10 | P0 | ombro direito sobe |
| 21 | Gancho | Aim cyan down | mirando ciano para baixo | 1 | não | 10 | P0 | ombro desce |
| 22 | Gancho | Aim cyan diagonal up | ciano 45° acima | 1 | não | 10 | P0 | direção intermediária |
| 23 | Gancho | Aim cyan diagonal down | ciano 45° abaixo | 1 | não | 10 | P0 | direção intermediária |
| 24 | Gancho | Fire red | disparando gancho vermelho | 2 | não | 10 | P0 | recuo curto; corpo inclina |
| 25 | Gancho | Fire cyan | disparando gancho ciano | 2 | não | 10 | P0 | recuo curto; martelo recua |
| 26 | Gancho | Dry fire red | clique sem alvo vermelho | 1 | não | 10 | P1 | braço treme; nenhum gancho sai |
| 27 | Gancho | Dry fire cyan | clique sem alvo ciano | 1 | não | 10 | P1 | idem para o martelo |
| 28 | Gancho | Attached single red | só foice presa | 2 | sim | 8 | P0 | braço firme; pernas para trás |
| 29 | Gancho | Attached single cyan | só martelo preso | 2 | sim | 8 | P0 | corpo pende para o lado |
| 30 | Gancho | Attached dual | dois ganchos presos | 2 | sim | 8 | P0 | corpo em Y; peito aberto |
| 31 | Gancho | Brace | brace com dois ganchos | 2 | sim | 6 | P0 | corpo compacto, ferramentas puxando |
| 32 | Gancho | Swing pump | bombeando o balanço | 4 | sim | 10 | P0 | pernas para frente/trás; braços fixos |
| 33 | Gancho | Boost | impulso tangencial | 2 | não | 12 | P0 | corpo esticado na tangente |
| 34 | Gancho | Pull | puxando caixa/âncora | 2 | sim | 8 | P0 | tronco inclina na direção do objeto |
| 35 | Inimigo | Yellow stuck | foice presa no inimigo amarelo | 1 | não | 8 | P1 | ferramenta esticada; corpo firme |
| 36 | Inimigo | Yellow aim | mirando o inimigo amarelo | 2 | sim | 8 | P1 | tensão nos ombros |
| 37 | Inimigo | Yellow launch | lançando o inimigo amarelo | 2 | não | 12 | P1 | impulso para frente |
| 38 | Inimigo | QTE struggle | QTE, sendo puxado | 2 | sim | 10 | P1 | corpo tensionado; ferramenta presa |
| 39 | Inimigo | QTE success | QTE concluído | 1 | não | 10 | P1 | soltura e recuperação |
| 40 | Inimigo | Pull-to-enemy impact | impacto ao puxar inimigo | 2 | não | 12 | P1 | corpo avança; ferramenta recua |
| 41 | Dano | Hurt | dano não letal | 2 | não | 10 | P0 | recuo de cabeça/tronco; sem sangue |
| 42 | Dano | Death | morte | 4 | não | 10 | P0 | colapso em 4 estágios |
| 43 | Dano | Respawn | renascendo | 2 | não | 8 | P0 | recuperação e reativação |
| 44 | Combate | Scythe slash | golpe de foice | 3 | não | 12 | P1 | windup, corte, recuperação |
| 45 | Combate | Hammer slam | golpe de martelo | 3 | não | 10 | P1 | erguer, impacto, recuperação |
| 46 | Combate | Guard / parry | defesa com as ferramentas | 2 | não | 10 | P1 | foice e martelo cruzados |
| 47 | Interação | Use button / lever | apertando botão/alavanca | 2 | não | 8 | P1 | usar ponta da ferramenta, sem mão |
| 48 | Interação | Rescue prisoner | libertando prisioneiro | 2 | não | 8 | P1 | ajoelhar e recolher ferramenta |
| 49 | Interação | Memory / echo | tocando memória | 2 | não | 8 | P1 | postura receptiva; luz é VFX |
| 50 | Polimento | Idle look up | olhando para cima | 2 | sim | 4 | P2 | sutil |
| 51 | Polimento | Idle look down | olhando para baixo | 2 | sim | 4 | P2 | sutil |

---

## 4. Grupos de entrega

Preferência: **um PNG por grupo**, todos com 8 colunas.

| Arquivo | Conteúdo | Frames | Células |
|---|---|---:|---:|
| `player_locomotion.png` | 01–09 | 24 | 8×3 |
| `player_wall.png` | 10–13 | 17 | 8×3 |
| `player_hook.png` | 14–34 | 32 | 8×4 |
| `player_enemy.png` | 35–40 | 10 | 8×2 |
| `player_damage_combat.png` | 41–49 | 22 | 8×3 |
| `player_polish.png` | 50–51 | 4 | 8×1 |

**Total:** 109 frames.

Se o gerador não conseguir todos, entregar nesta ordem:

1. `player_locomotion.png`;
2. `player_wall.png`;
3. `player_hook.png`;
4. `player_damage_combat.png`;
5. `player_enemy.png`;
6. `player_polish.png`.

---

## 5. Regras de pose

### Sem mãos

- Não desenhar mãos, dedos, palmas ou pulsos.
- A foice e o martelo são as extremidades dos braços.
- Em parede, o contato é feito com **antebraços e ferramentas**, não com mãos.
- Em botão/alavanca, usar a ponta da foice ou o campo magnético do martelo.

### Armas

- **Foice vermelha:** braço esquerdo; lâmina curva, corrente curta, cabo mecânico.
- **Martelo ciano:** braço direito; cabeça pesada, bobinas, energia ciano.
- As duas armas devem ser reconhecíveis na silhueta, mesmo em 80×80.
- Não trocar os lados.
- Não desenhar armas de fogo, espadas ou ganchos de mão.

### Gancho

- A corda é do motor; no sprite, mostrar apenas a ferramenta e a pose.
- O gancho sai da ponta da foice ou da cabeça do martelo.
- Mira em 5 direções por arma: frente, cima, baixo, diagonal cima, diagonal baixo.
- Se o gerador só conseguir 3 direções, priorizar frente, cima e baixo.
- Em `Attached single`, o braço correspondente fica tenso e o outro equilibra.
- Em `Attached dual`, os dois braços ficam abertos; corpo em Y.
- Em `Brace`, corpo compacto e ferramentas puxando.

### Parede

- Wall cling: corpo de lado, quadril próximo, ferramentas firmes.
- Climb up: 6 frames, alternância diagonal.
- Climb down: 6 frames, joelhos dobrados.
- Wall jump: 3 frames — compressão, impulso, saída.

### Dano e morte

- Hurt: 2 frames, recuo seco; flash é VFX, não sprite.
- Death: 4 frames de colapso.
- Respawn: 2 frames de recuperação.
- Sem sangue ou gore.

### Combate

- Foice: 3 frames, corte horizontal curto.
- Martelo: 3 frames, impacto pesado.
- Guarda: 2 frames, ferramentas cruzadas.
- O combate é P1; não precisa estar no primeiro lote P0.

---

## 6. Mapa com o que já existe

O protótipo atual usa:

| Placeholder | Uso | Substituto na tabela |
|---|---|---|
| `Idle1–4` | parado | 01 |
| `Run1–8` | correndo | 02 |
| `Jump` | pulo/queda | 05–08 |
| `Hang1` | wall cling | 10 |
| `Hang4` | gancho/brace/inimigo | 28–31 |

Os frames `Hang2` e `Hang3` podem ser descartados ou usados como transições.

---

## 7. O que não pedir

- mãos humanas;
- corda comprida desenhada no sprite;
- VFX de impacto, faísca ou flash;
- sombra;
- cenário;
- texto/UI;
- armas de fogo;
- espada;
- dash, charged dash, natação, escada ou controle de robô;
- frames copiados de SANABI;
- 360 poses de mira: usar 5 direções e deixar o motor interpolar.

---

## 8. Resumo para o gerador

```text
Crie um sprite sheet de pixel art 80x80 para o protagonista ciborgue de
Pindorama. Ele NÃO tem mãos: o braço esquerdo termina em uma foice vermelha
e o direito em um martelo magnético ciano. As ferramentas também lançam os
ganchos. Personagem facing right, pivô center, 2 px de padding, fundo
transparente, sem corda/VFX/sombra/texto.

Entregue 6 grupos de 8 colunas:
locomotion (24), wall (17), hook (32), enemy (10),
damage/combat/interactions (22), polish (4). Total 109 frames.

Prioridade P0: idle, run, jump, fall, land, wall cling/climb/jump,
aim/fire/attached/brace/boost/pull, hurt/death/respawn.

Mantenha a foice à esquerda e o martelo à direita, com silhouette legível.
```
