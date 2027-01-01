---
name: menu-que-nasce-do-botao
description: Menu contextual que cresce a partir do botão que o abriu (transform-origin no botão, escala a partir de ~0,95, saída mais rápida que a entrada). Use nos menus de opções do app de academia — exercício, treino salvo e série — em vez de menu surgindo do nada ou modal pra ação simples.
---

# Menu que nasce do botão

## O que é

O menu não aparece solto na tela: ele nasce do botão que a pessoa tocou. Começa pequeno, colado naquele botão, e cresce até o tamanho final na direção em que vai ficar aberto. Fechar é o caminho inverso: ele encolhe de volta pra dentro do mesmo botão. A pessoa sempre sabe de onde o menu veio e pra onde ele voltou — ninguém fica procurando "o que foi que abriu isso?".

O truque inteiro é um só: a origem da transformação (`transform-origin`) fica no canto do menu mais perto do botão, e a animação é só `transform` + `opacity`. Nada de animar largura, altura ou posição.

## Onde usar no app de academia

- **Menu do exercício** (botão `...` na linha da biblioteca de 684, no detalhe 3D ou dentro do treino): Adicionar ao treino, Substituir, Ver músculos, Favoritar, Excluir do treino. O menu cresce a partir do `...` daquela linha — a pessoa sabe de qual exercício ele é, mesmo com a lista cheia.
- **Menu do treino salvo** (Hoje / Histórico): Renomear, Duplicar, Compartilhar/exportar, Excluir. Nasce do botão do card daquele treino.
- **Opções da série no modo treino** (só se for raro e não atrapalhar): série de aquecimento, marcar falha, observação. Botão pequeno ao lado da série, menu nascendo dele — sem sair da tela, sem modal no meio do treino.
- **Menu de filtro/ordenação** da biblioteca, nascendo do botão de filtro.

Regra de bolso: menu curto de ações sobre UM item, aberto por um botão visível = nasce do botão.

## Onde NÃO usar

- **Decisão bloqueante ou destrutiva** (descartar treino em andamento, apagar histórico): isso é modal com confirmar/cancelar, ou segurar pra confirmar. Menu que nasce não confirma nada.
- **Conteúdo grande ou com formulário** (editar séries/carga, passo a passo do exercício): sheet arrastável ou página, não menu.
- **Navegação principal** (Hoje, Exercícios, Treino, Histórico): barra inferior fixa, aba ativa deslizando. Menu escondido pra navegação principal, nunca.
- **Ação principal da tela** (Começar treino, Concluir série): botão grande direto, sem menu no caminho. Na academia é uma mão e pressa — menu é pra ação secundária.
- **Lista longa de escolha** (escolher exercício substituto entre dezenas): página/sheet com busca, não menu gigante nascendo de botãozinho.

## Como fazer

### Origem (o coração da skill)

- Posicione o menu ancorado ao botão (abaixo dele, alinhado à borda mais perto). Se não couber embaixo, abre pra cima; se não couber na direita, alinha pela esquerda. Nunca sair da tela nem cobrir o botão que o abriu.
- `transform-origin` = canto do menu mais próximo do botão: menu abaixo e à direita do botão → `top left`; abaixo e à esquerda → `top right`; acima → `bottom left` / `bottom right`. É isso que faz ele "crescer de onde clicou" em vez de inflar do centro.
- Botão fica visível e com estado ativo enquanto o menu está aberto (fundo/borda acesa), pra amarrar os dois visualmente.

### Timing e valores

- **Abrir:** 200–250ms, `scale(0.95) → scale(1)` + `opacity 0 → 1`, ease-out forte `cubic-bezier(.16,1,.3,1)`. Nunca `scale(0)` — menu nascendo do nada absoluto parece bug, não crescimento.
- **Fechar:** 60–75% do tempo de abrir (algo como 130–180ms), mesmo caminho inverso, encolhendo pra origem. Saída sempre mais rápida que entrada.
- **Itens dentro:** no máximo um stagger curto de 20–35ms entre itens, teto ~150ms — ou nenhum. Menu de 5 itens não é desfile; a pessoa quer tocar logo. Item já nasce tocável, animação não bloqueia o toque.
- **Só `transform` e `opacity`.** Proibido `transition: all`, animar `width`/`height`/`top`/`left`. Sombra/borda já vêm prontas no estado final, não animam junto.
- **Interruptível:** tocou fora ou tocou no botão de novo no meio da abertura → fecha a partir do ponto atual, sem pular pro fim pra depois fechar. Transição CSS faz isso sozinha; keyframes travados, não.
- **Alvo de toque:** cada item com no mínimo 48px de altura, largura inteira do menu tocável. Ícone centralizado, sem colidir com o texto, uma família de ícones só.

### Teclado e foco (desktop e acessibilidade)

- Abriu → foco vai pro primeiro item (ou pro menu, com setas navegando). `Esc` fecha e **devolve o foco pro botão** que abriu. Setas ↑/↓ andam nos itens, `Enter`/`Espaço` escolhe, `Tab` fecha e segue o fluxo.
- Botão com `aria-haspopup="menu"` e `aria-expanded` true/false; menu com `role="menu"`, itens com `role="menuitem"`. Item destrutivo (Excluir) em vermelho só no texto/ícone, separado por divisor — cor nunca é o único sinal, o rótulo diz o que faz.
- Fechar ao tocar fora, ao rolar a lista por baixo ou ao trocar de aba. Escolher um item fecha o menu e executa — confirmação simples é morph no lugar ou toast curto, nunca outro modal empilhado.

### Reduced-motion

- Com `prefers-reduced-motion`: sem crescimento. Menu aparece com fade ≤150ms (ou direto), já no lugar final, e some igual. Origem, foco e `Esc` continuam valendo — só o movimento sai.

## Checklist de prova

- [ ] Screenshot/vídeo curto: menu nascendo do botão certo (exercício, treino salvo), crescendo da origem, não do centro nem do nada.
- [ ] Fechar encolhe de volta pro mesmo botão e é visivelmente mais rápido que abrir.
- [ ] Menu no fim da lista / canto da tela abre pra cima ou pro outro lado sem sair da tela e sem cobrir o botão.
- [ ] Tocar fora, tocar no botão de novo e `Esc` fecham; foco volta pro botão.
- [ ] Setas + Enter funcionam no teclado; `aria-expanded` muda de verdade.
- [ ] Item com 48px+, ícone centralizado sem colisão, toque com uma mão sem mirar.
- [ ] Reduced-motion ligado: fade curto, zero crescimento, tudo continua funcionando.
- [ ] Console limpo, sem salto de layout da lista ao abrir/fechar.
