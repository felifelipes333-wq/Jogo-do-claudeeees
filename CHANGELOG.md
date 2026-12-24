# CHANGELOG

## 9.7
- Novo visual de Cidy (lamparina parado e andando) e folha própria de Peter.

## 9.6
- Animações dos 20 monstros refeitas a partir de uma pose por monstro, com mais quadros.
- Fim do pisca-pisca entre parado e andando e da troca rápida de direção.

## 9.5
- Estrela e lamparina refeitas em pixel art, com galho de constelação.

## 9.4
- Vida virou uma estrela: cada ponta é um ponto de vida e se apaga devagar.
- Uma lamparina grande mostra a Fé, com a marca do custo da habilidade.
- Habilidade especial custa 60 de Fé; golpe custa 2 e golpe carregado custa 8.
- Jogo novo começa com a lamparina cheia.

## 9.3
- Sprites novos de Cidy.
- Pulo duplo, ataque aéreo, coluna de luz, tombo e efeitos.

## 9.2
- HUD novo: medalhão das duas estrelas, lamparinas de Fé e barra de vida.
- Avisos do sistema removidos; ganho de Fé aparece como "+N" amarelo.
- Nome da região grande, branco, com surgimento e saída lentos.
- Botões do controle podem ser trocados.

## 9.1
- Suporte a controle.
- Removida a linha de teclas do rodapé.
- Nome e vida do monstro só aparecem ao atacá-lo.
- Transições suaves de tela, música e texto.
- Detalhes em `docs/melhorias_9_1.md`.

## 9.0 (testada no Godot 4.3)
- Documento oficial da história aplicado: regiões, classes, abertura, pistas, revelação, batalha contra Peter e final.
- Detalhes do que é oficial, rascunho ou pendente em docs/estado_9_0.md.
- Saves antigos mantêm a Fé, mas começam no primeiro santuário.

## 8.0 (testada no Godot 4.3)
- 8 mapas com estruturas próprias, em arquivos de texto (`data/maps`): arcos, muralhas, catacumbas, zigurate, galhos sobre espinhos, ilhas, torre e fragmentos.
- Espinhos ferem e devolvem Cidy ao último chão seguro. Pulo um pouco mais alto (470).
- Monstros de chão não se jogam de beiradas.
- O idioma vale para o jogo inteiro (`data/traducao.json`).
- Roteiro em `data/historia.json`, com pontos de cena marcados nos mapas.
- `tools/check_maps.py` confere se os mapas podem ser atravessados.
- Saves antigos mantêm a Fé, mas começam no primeiro santuário.

## 7.0 (testada no Godot 4.3)
- Menu principal com a arte e a música do autor: New Game, Continue, Settings, Credits, Quit.
- Configurações salvas: volumes, tela cheia, tamanho da janela, VSync, partículas, nomes, dicas, música no jogo, idioma do menu e troca de teclas.
- Menu de pausa com retorno ao menu principal.
- A derrota do Sacerdote passou a ser salva.

## 6.0 (testada no Godot 4.3)
- Regiões com o dobro da largura (mundo de 22400 px) e caminhos em altura; a câmera sobe junto.
- Cenários refeitos: três camadas de parallax, um marco gigante por região, objetos de chão, luzes e nuvens.
- Trilha original: 8 temas de região, 1 tema de chefe e 11 efeitos. Tecla M desliga o som.
- 8 memórias colecionáveis (+20 de Fé cada), com textos provisórios, salvas no progresso.
- 41 inimigos distribuídos (antes 24), com as mesmas 20 espécies.
- Saves antigos mantêm a Fé, mas começam no primeiro santuário.

## 5.0 (testada no Godot 4.3)
- 20 monstros recortados das folhas do autor (movimento e dano), no lugar dos sprites provisórios.
- Novo recurso de espécie (`data/species`), ligado a uma classe e uma raça; a forma é escolhida por aparição.
- Mundo ampliado de 2600 para 11200 px: 8 regiões com céu, duas camadas de parallax, chão próprio e partículas.
- Um santuário por região e mapa de progresso no HUD. O Sacerdote fica no fim da Cidadela.
- Plataformas de um sentido, alcançáveis com o pulo, que não prendem os monstros grandes.
- Saves antigos mantêm a Fé, mas começam no primeiro santuário.

## 0.4 (não testada no Godot)
- Cidy com sprites da folha original em SpriteFrames: idle, andar, correr, pulo, queda, aterrissagem, dash, ataque, carregado, lanterna, dano e morte.
- Novo: andar (C) e ataque carregado (segurar J).
- Sistema de monstros com raça, classe e forma; 7 classes e 6 formas. `consumed.gd` foi substituído pela classe Errante.
- Sprites provisórios para os monstros e o Sacerdote.
- Santuários e viajante viraram zonas seguras.
- Correções: trechos de `hud.gd` e `priest.gd` com `:=` sem tipo inferível; disparo do Sacerdote agora sai depois do aviso; projéteis respeitam a pausa e somem ao renascer.

## 0.3
- Refinamento do movimento de Cidy: aceleração, coyote time e buffer de pulo.
- Animação procedural de corrida, salto, ataque e dash.
- NPC viajante com diálogos sequenciais.
- Três regiões nomeadas ao longo do percurso.
- Sacerdote com projéteis e segunda fase com disparo triplo.
- Checkpoints e salvamento local nos altares.
- Retorno ao último checkpoint após derrota.
- HUD atualizado e pausa via Esc.

## 0.2
- Dash, ataque, explosão de Fé e Sacerdote.
- Cenário expandido e HUD separado da câmera.

## 0.1
- Movimento básico, Consumido, altares e primeira área.
