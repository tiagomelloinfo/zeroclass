# Diário de bordo: Zeroclass

Leia este arquivo no início de cada sessão nova. Ele resume o que o projeto é, como o código
está organizado, as decisões já tomadas e o que ficou pendente. **Atualize ao final de cada sessão**
(seção "Histórico" e, se mudou algo, as demais).

## O que é

- **Crônicas de Brumaclara**: RPG de ação isométrico em navegador. O herói protege o vilarejo de Pedravelha.
- Repositório: `tiagomelloinfo/zeroclass`, público. Jogo online via GitHub Pages: https://tiagomelloinfo.github.io/zeroclass/
  (Pages publica a raiz do `main`; cada push no `main` atualiza o site em 1–2 min).
- Origem: um artefato do Claude chamado "Zeroclass" (slug `c44267d0-dad5-4df2-8d6e-b647053950a8`).
  O repositório é a fonte da verdade; o artefato recebe uma cópia do `index.html` a cada atualização.
- Idioma de tudo (jogo, textos, commits, conversa com o dono): **português do Brasil**.

## Arquivos

| Arquivo | Papel |
|---|---|
| `index.html` | O jogo inteiro: HTML + CSS + JavaScript puro, sem build, sem dependências (só Google Fonts: Pirata One e Alegreya Sans) |
| `README.md` | Descrição pública, link para jogar, controles |
| `memory.md` | Este diário |
| `CLAUDE.md` | Carregado automaticamente pelo Claude Code; manda ler este diário e atualizá-lo |

O projeto antigo (RPG de slimes com batalha ATB e scripts Python de assets) foi apagado no commit `9868c27`
a pedido do dono; continua no histórico do git.

## Tecnologia

- Canvas 2D desenhado por código (nenhuma imagem): tiles isométricos, personagens (`hum()`), lobos, gosmas, prédios.
- Todo o script fica dentro de um bloco `{ ... }`: nada vaza para `window`.
- Progresso no `localStorage`, chave `brumaclara_save_v2` (salva a cada 15s, ao fechar a aba e em ações importantes).
- Mapa 72×72 (`MW`), gerado de forma determinística (`gen()` com semente fixa). Vilarejo murado entre 22 e 50 nos dois eixos (`VA`/`VB`), portões em 35–37, praça 31–41, poço em 36,36.
- Ruas e praça do vilarejo de **terra batida** (tile 1; o vilarejo é pobre, chão só de terra e grama, o tile 5 de pedra não é usado): anel em volta da praça (linhas/colunas 29–30 e 42–43), cruz principal (35–37) e viela na muralha sul (48–49).
  As portas dos prédios ficam na face `y+h` (viradas para +y), por isso cada prédio tem uma rua ou fileira livre logo abaixo.
- **Três camadas de desenho** (variável global `LY`, `render()` percorre a lista ordenada três vezes):
  0 = chão (terreno em chunks, sombras via `sh()`, canteiros, marcas e anéis no solo), 1 = meio (troncos, paredes, objetos,
  personagens, projéteis, partículas), 2 = alto (copas, telhados, chaminés/fumaça, topo das torres, toldos, telhado do poço).
  Uma camada nunca cobre a de cima. Cada função de desenho (`drawObj`, `drawBld`, `drawTower`, `drawEnemy`, `drawPlayer`, `drawNPC`,
  `drawAlly`) olha `LY` e desenha só a sua parte. Árvores têm dois sprites (tronco/copa, flag `TM`). Telhado e copa ficam
  translúcidos quando o jogador está atrás/embaixo. Escala: personagem ≈ 45 de altura; casa de 1 andar 62–72, sobrado (`fl:2`, vigas e janelas por andar) 92–100, torres 84.
  O telhado nunca cobre quem está na frente; o esmaecimento de quem está atrás cresce com a altura do prédio.
- **Ordem de profundidade (`depthSort`)**: cada item tem uma caixa no chão (`boxOf`: prédio = área inteira, cerca = linha,
  objeto = tile, personagem = 0,5×0,5). A fica atrás de B se `A.x1<=B.x0` ou `A.y1<=B.y0`; só pares que se cruzam na tela
  geram restrição, e a lista é ordenada topologicamente (desempate por x+y). Substituiu o `sort` antigo, que não era
  transitivo e deixava cercas e copas de trás aparecendo por cima de prédios grandes.
- **Tileset de objetos `OBJDEF`**: por tipo, `sh` (sombra), `col` (colisão: `'tile'` = tile inteiro, número = círculo
  de raio em tiles no centro, 0 = atravessável) e `top` (tem parte no alto). `put()` grava `BL` (bloqueio, usado pelo A*) e
  `CO` (raio do círculo). `blockedAt()` testa a caixa do personagem contra cada tile: inteiro ou círculo.
  O corrimão da ponte é o objeto `rail` (meio, sem colisão).
- As quatro estradas terminam em barricadas (`barrier`) com placa "ESTRADA FECHADA" perto das bordas do mapa; `EXITS` dispara o aviso ao chegar perto.

## Mapa do código (`index.html`)

O script é dividido por comentários `/* ---------- NOME ---------- */`. Procure por eles:

- **DADOS**: `GEN` (gêneros), `FIST` (desarmado), `IT` (equipamentos, criados com `I_()`), `SLOT`/`SLOTS_EQ`,
  `CONS` (consumíveis), `SCHOOL` + `SKL` (habilidades por escola, criadas com `K()`), `SK` (índice id→habilidade),
  `TYPE`/`ICO` (tipos de efeito e ícones), `EN` (inimigos), `QS` (missões).
- **MAPA / NPCs / INIMIGOS**: geração do mundo, lista `NPC` (campos `q` = missão, `school` = mestre, `shop` = loja), spawns `SP`.
- **ESTADO**: `G` (relógio, pausa, modais abertos), `P` (jogador), `st` (atributos calculados), `calc(lvl, eq)`, `recalc()`, `START_EQ`.
- **PERSONAGENS**: `hum()` desenha qualquer humano a partir de um objeto de aparência (`hair`, `long`, `armor`, `robe`, `hat`, `shield`, `wep`...);
  `look(gen, eq)` monta a aparência do jogador a partir do gênero e do equipamento (`it.v` de cada item).
- **COMBATE**: `roll`, `hit`, `kill` (ouro, XP, drops, progresso de missão), `pAttack` (ataque básico conforme a arma),
  `useSkill` (todos os tipos de efeito), `useCons`/`potion` (consumíveis), `reqOk(K)` (requisito de arma).
- **UPDATE**: laço do jogo (buffs, movimento, IA dos inimigos, projéteis, efeitos).
- **DIÁLOGOS**: `dlg()`, `questOpts()`, `talk(n)` (o que cada NPC oferece).
- **ÍCONES DE ITENS / EQUIPAR / PERSONAGEM / ITENS / LOJAS E MESTRES**: as interfaces novas.
  `equipItem(i)`, `unequip(slot)`, `sheet()`/`renderSheet()` (tecla C), `openInv()`/`renderInv()` (tecla I),
  `openShop(kind, tab, school)`/`renderShop()` (kind = `cons`, `equip` ou `train`). `note()` mostra um aviso dentro do modal; `rerender()` redesenha o modal aberto.
- **BARRA / GRIMÓRIO**: barra de 4 espaços (`P.bar`), livro de habilidades (tecla G).
- **SALVAR / INÍCIO / CRIAÇÃO / ENTRADA**: `save`, `loadSave`, `start(data)` (normaliza o save), tela de criação, teclado/toque.

### Estrutura do jogador `P` (salva)

`name, gen ('m'|'f'), lvl, xp, gold, x, y, inv {pv,pm,pvg,pmg,forca,pedra,retorno}, bag [ids de IT],
eq {wep,off,head,body,acc}, learn [ids de SK], bar [4 ids|null], q/qp (missões), hour`.

## Regras de design (decididas pelo dono, não mudar sem pedir)

1. Não existem raças nem classes: todo personagem é **humano**.
2. O jogador escolhe o **gênero** (feminino = cabelo longo, escala 0,95).
3. Subir de nível **não ensina nada**: só aumenta vida, mana, ataque, defesa e regeneração.
4. Existe interface para **trocar equipamentos** (C) e para **itens** (I).
5. **Toda** habilidade/magia é aprendida com um NPC, pagando ouro (com nível mínimo).
6. NPCs obrigatórios: vendedor de consumíveis (Mercadora Iara), vendedor de equipamentos (Ferreira Doroteia),
   mago (Arquimago Orvel), mestre da espada (Mestra Kaela), caçador (Caçador Bran, arco e flecha), gatuno (Gatuno Vesper, furto).

## Conteúdo atual

- **Prédios** (x,y,w,h): Estalagem do Javali Dourado 23,24,5,4 · Loja de Itens 31,25,4,3 · Ferraria 44,24,4,4 · Casa do Arquimago 24,31,3,3 ·
  Cabana do Caçador 45,31,3,3 · Templo da Aurora 23,44,5,4 · Casa do Ancião 45,44,4,4 · 4 casas sem dono. Campo de treino da Kaela (bonecos `dummy`) em 38–41,23–28.
  Placas com texto (`sign2`) na frente da Estalagem, da Loja de Itens e da Ferraria; placa suspensa no prédio via `sign` (1 caneca, 2 bigorna, 3 poção).
- **NPCs** (posição x,y): Bertoldo 46.5,48.5 (missão Grakk) · Doroteia 47.5,28.5 (equipamentos) · Ulrico 27.5,28.5 (quarto, boatos, missão gosmas) ·
  Tomás 33.5,23.5 (missão bandidos) · Marta 21.5,15.5 (missão lobos, fora do vilarejo) · Iara 34.5,28.5 (na porta da Loja de Itens) ·
  Orvel 27.5,33.5 · Kaela 39.5,26.5 · Bran 46.5,34.5 · Vesper 28.5,46.5. Lojas e mestres aparecem em lilás no minimapa.
  A Sacerdotisa Liane foi removida a pedido do dono; ao morrer, o jogador desperta na frente do templo (25.5,48.5).
- **Escolas**: magia (8 habilidades, sem requisito), esgrima (7, arma corpo a corpo), arquearia (6, arco), furto (6; veneno e passo sombrio pedem corpo a corpo).
  Tipos de efeito novos: `steal` (Furtar/Pilhagem; cada inimigo só uma vez, `e.robbed`) e buff `hide` (Bomba de Fumaça: inimigos não notam o jogador; qualquer golpe revela).
- **Equipamentos**: 29 peças em 5 espaços. Arma define `type` (melee/ranged/magic), alcance e velocidade. `two:1` = duas mãos (bloqueia escudo).
  `lv` = nível mínimo. `rare:1` = não vendido na loja (Machado de Grakk, drop garantido do chefe). Venda = metade do preço.
- **Drops**: 12% de poção por inimigo; 5% de equipamento simples de bandidos e goblins.
- Atributos base: vida 50 (+20%/nível), mana 30 (+6/nível), ataque 4 (+1,5/nível) + arma, defesa 1 (+0,6/nível) + armadura.
- Regeneração de vida/mana é lenta de propósito (10% do valor original: vida 0,04+0,005/nível por s, mana 0,12+0,01/nível por s; ×4 e ×3 fora de combate).
- Dormir na estalagem (5 ouro) avança 8 horas do relógio do jogo e restaura vida e mana. Poço da praça desenhado 1,7× maior (`WS`).

## Como testar

Não há testes automatizados. Playwright e Chromium já vêm no ambiente de nuvem. Método usado:
1. Copiar `index.html` para a pasta temporária e expor o estado só na cópia, trocando
   `requestAnimationFrame(frame);requestAnimationFrame(preview);` por essa mesma linha seguida de
   `window.__t={get P(){return P},get st(){return st},NPC,EM,SK,IT,useSkill,talk,openShop,equipItem,useCons,update,gainXP,...};`
2. Bloquear Google Fonts com `page.route(/fonts\.(googleapis|gstatic)/, r=>r.abort())` (sem internet no teste).
3. Abrir com `file://`, clicar em `#bStart`, chamar as funções via `__t` e tirar screenshots (computador 1280×800 e `devices['iPhone 13']`).
4. Conferir `pageerror` vazio. Nunca commitar a cópia com `__t`.

## Fluxo de trabalho

- Desenvolver no branch indicado pela sessão (ex.: `claude/zeroclass-github-2tru4e`) e, com o ok do dono, enviar ao `main`
  (o dono autorizou atualizar o `main` diretamente; foi feito por fast-forward, sem PR).
- Commits em português, mensagem descritiva.
- A API do GitHub Pages é bloqueada para o Claude neste ambiente: mudanças de configuração do Pages o dono faz em Settings → Pages.

## Histórico

- **Sessão 1 (2026-12-03)**
  - Substituído o projeto antigo pelo artefato "Zeroclass" (`9868c27`); README novo.
  - GitHub Pages ativado pelo dono (branch `main`, raiz); link no README (`06f3919`).
  - Reformulação pedida em 12 itens (`9ca9cb5`): fim de raças e classes, escolha de gênero, nada aprendido por nível,
    telas de equipamento e itens, lojas (Iara, Doroteia), mestres (Orvel, Kaela, Bran, Vesper), habilidades de furto.
    Save mudou para `brumaclara_save_v2` (saves antigos deixam de aparecer).
  - Criado este `memory.md` e o `CLAUDE.md` que aponta para ele.
  - Artefato "Zeroclass" republicado com a versão nova.
- **Sessão 1, parte 2 (2026-12-03)**: pedido em 5 itens.
  - Removida a Sacerdotisa Liane (missão das gosmas passou para o Estalajadeiro Ulrico; texto de morte reescrito).
  - Vilarejo redesenhado: muralha de 24–48 para 22–50, ruas calçadas em anel, quarteirões com grama entre as casas.
  - Placas com texto na Estalagem (a Taverna virou Estalagem) e na Ferraria; a Mercadora Iara ganhou a Loja de Itens.
  - Barricadas e placas "ESTRADA FECHADA" nas saídas norte, sul, leste e oeste, com aviso na tela.

- **Sessão 1, parte 3 (2026-12-03)**: pedido de 3 camadas e colisão precisa.
  - Render em chão/meio/alto; sombras de tudo passaram para a camada do chão; corrimão da ponte saiu do chunk do chão.
  - Tabela `OBJDEF` com colisão por tipo (troncos, lampiões, barris etc. viraram círculos; arbustos agora colidem; flores não).
  - Paredes dos prédios mais altas.

- **Sessão 1, parte 4 (2026-12-03)**: casas mais altas em proporção aos personagens.
  - Estalagem, Casa do Arquimago e Casa do Ancião viraram sobrados (`fl:2`); demais casas com ~1,5× a altura do personagem; torres da muralha mais altas.
  - Porta com altura limitada (não cresce junto com a parede); placa suspensa fica no térreo.

- **Sessão 1, parte 5 (2026-12-03)**: cercas e copas atrás das casas apareciam por cima delas; nova ordenação `depthSort`.

- **Sessão 1, parte 6 (2026-12-03)**: regeneração de vida e mana reduzida a 10%; dormir passa 8 horas;
  ruas e praça de terra (sem calçamento); poço maior.

## Ideias e pendências (não pedidas ainda)

- Preços, bônus e níveis mínimos foram escolhas do Claude: o dono pode querer ajustar o balanceamento.
- Não há limite de nível nem conteúdo depois de derrotar Grakk.
- Código morto da versão antiga ainda existe sem uso: tipos `summon`, `turret`, `aura`, `hot` e o desenho de aliados (`ALLY`).
- O artefato "Zeroclass" no Claude espelha o `index.html` do `main`: ao mudar o jogo, republicar o artefato também (publish_files com `index.html`).
