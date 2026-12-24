# Cidy — Ecos das Estrelas (protótipo 9.7)

Metroidvania 2D em Godot 4.3+.

## Estado desta versão
Testada no Godot 4.3 com `tools/smoke_test.gd`: cada um dos 41 inimigos ataca e morre, o Sacerdote cai, Cidy renasce e sobe até as 8 memórias; a música troca por região e no chefe. **Ainda falta jogar manualmente** para avaliar ritmo, dificuldade e sensação dos golpes.

## Executar
Extraia o ZIP, importe `project.godot` no Godot, espere a importação das imagens terminar e pressione F5.

## Menu
O jogo abre em `scenes/Menu.tscn`. As configurações ficam em `user://cidy_settings.cfg`. Teste do menu: `godot --script res://tools/menu_test.gd` (apaga o save local).

Música do menu: *Stone-Hall Lament*, voxiferousscenes3047, feita com Suno. Confira a licença antes de vender o jogo.

## Roteiro e mapas
- História: `data/historia.json` (português e inglês).
- Mapas: `data/maps/regiao_0.txt` a `regiao_7.txt`. Depois de editar, rode `python3 tools/check_maps.py`.
- Teste no motor: `python3 tools/check_maps.py --jumps /tmp/jumps.json` e `godot --headless --fixed-fps 60 --script res://tools/smoke_test.gd`.
- Ao exportar o jogo, inclua `*.txt, *.json` nos arquivos não-recurso do preset.

## História
Documento oficial em `docs/historia_oficial.pdf`; estado da implementação em `docs/estado_9_0.md`.

## Controles
| Tecla | Ação |
|---|---|
| A/D ou setas | correr |
| C (segurar) | andar |
| Espaço | pular (de novo no ar: pulo duplo) |
| Shift | dash (invulnerável durante o dash) |
| J | ataque |
| J (segurar 0,55 s e soltar) | ataque carregado: 3 de dano, quebra o escudo, atinge o Espectro intangível |
| K | explosão de Fé (60) |
| E | conversar / altar |
| M | liga/desliga o som |
| Esc | pausa |

Controle (gamepad) suportado; botões e mudanças da versão em `docs/melhorias_9_1.md` `docs/melhorias_9_2.md` e `docs/melhorias_9_3.md`. Estado completo: `docs/Cidy_Documentacao_9_7.pdf`.

## Monstros
Cada monstro combina **raça** (`data/races`), **classe** (`data/classes`) e **forma** (`data/forms`). Os valores podem ser editados no Inspetor. A posição e a combinação ficam nos mapas (`data/maps`).

| Classe | Comportamento |
|---|---|
| Errante | patrulha e arranha |
| Caçador | persegue e salta |
| Guardião | escudo frontal; martelo com onda no chão |
| Corruptor | mantém distância; esporos que viram poças |
| Sentinela | fixa; raio de longo alcance |
| Devorador | investida e mordida; recupera vida |
| Espectro | flutua; intangível até atacar |

| Forma | Efeito além de cor e tamanho |
|---|---|
| Comum | nenhum |
| Irrecuperável | não desiste, ataca mais seguido, rende menos Fé |
| Deformado | maior, mais vida, corpo instável |
| Abissal | +1 de dano, deixa uma poça ao morrer |
| Ancestral | muita vida, golpes comuns não o interrompem |
| Desperto | mais rápido, recua ao ser ferido |

As raças (Povo do Reino, Povo da Floresta, Clero da Catedral) são **nomes provisórios**.

## Arte
- Cidy e Peter: folhas em `assets/source/` (`python3 tools/cut_cidy_v3.py`).
- Depois de `cut_monsters.py`, rode `python3 tools/animate_monsters.py`.
- 20 monstros: folhas em `tools/sheets/` (`python3 tools/cut_monsters.py`). A escolha dos quadros de cada animação está na tabela `S` do script.
- Cenários: pintados por `tools/build_world.py`, em `assets/world/`.
- Trilha e efeitos: compostos por `tools/make_audio.py` (precisa de ffmpeg), em `assets/audio/`.
- Sacerdote, viajante e altares continuam provisórios.

## Roteiro de teste
1. Atravesse as 8 regiões e observe tamanho, pés no chão e direção de cada monstro.
2. Lute com cada um e anote os que estão fáceis ou injustos.
3. Ative um santuário, morra e confira o retorno.

## Limitações
- O mundo é linear: ainda não há salas, portas, habilidades que abrem caminhos ou chefes além do Sacerdote.
- As folhas têm poucos quadros: parado é uma respiração simulada, a morte é o quadro de dano se desfazendo, e alguns monstros andam com poses alternadas.
- Os quadros de dano têm contorno mais escuro que os de movimento, e alguns mantêm pequenos pontos do fundo quadriculado.
- O Colosso é um inimigo forte, não um chefe com fases.
- Monstros mortos só voltam ao reabrir o jogo.
