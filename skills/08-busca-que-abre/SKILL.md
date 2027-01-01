---
name: busca-que-abre
description: Busca que nasce do ícone — a lupa desliza e vira o campo de texto no mesmo lugar, com foco imediato e fechamento mais rápido que a abertura. Use na biblioteca de 684 exercícios do app de academia quando a busca puder morar recolhida no topo; resultado filtra na hora, sem botão de aplicar.
---

# Busca que abre

## O que é

A busca começa como um botão de lupa. Tocou, a lupa desliza pro canto e o campo de texto cresce a partir dela, ocupando a largura disponível — o ícone vira o campo, no mesmo lugar, sem trocar de tela nem abrir outra caixa por cima. Fechou, o campo encolhe de volta até virar a lupa de novo.

A graça é continuidade: a pessoa vê de onde o campo veio e entende que aquilo é a mesma busca, só aberta. O erro clássico é o campo surgir do nada, empurrando a tela inteira ou piscando em outro canto.

Atenção ao limite desta skill: a animação é da **abertura do campo**, não da digitação. Digitar, filtrar e mostrar resultado é instantâneo e seco — busca animando a cada letra é lentidão disfarçada.

## Onde usar no app de academia

- **Biblioteca de exercícios (684)**: lupa no topo, ao lado do título e dos chips de músculo/equipamento. Tocou, o campo abre ocupando a linha do topo, teclado sobe, e a lista filtra enquanto digita — português e inglês, com e sem acento, apelido incluso ("supino reto", "bench press"). Sem botão "buscar" nem "aplicar".
- **Adicionar exercício ao treino / substituir exercício**: mesma busca que abre, dentro da sheet ou da tela de escolha, pra achar o substituto sem sair do fluxo.
- **Histórico** (fase 2, se precisar): lupa recolhida pra achar treino antigo pelo nome, sem roubar espaço do calendário.

Onde a busca é a ação principal e permanente da tela, ela já nasce aberta e fixa (ver "Onde NÃO usar") — esta skill é pra busca que pode morar recolhida e abrir sob demanda sem perder o lugar.

## Onde NÃO usar

- **Tela em que buscar é o trabalho principal e contínuo**: se a pessoa abre a tela pra buscar, campo já aberto e fixo no topo ganha de animação bonita. Não esconda atrás de lupa o que é o centro da tela.
- **Modo treino em andamento**: nada de busca abrindo no meio da série. Trocar exercício é ação deliberada (sheet própria), não campo escondido competindo com Concluir série e timer.
- **Campo de dado do treino** (kg, repetições, descanso): isso é stepper +/− grande, nunca campo de texto que abre. Teclado não é caminho principal na academia.
- **Filtro por chip** (músculo, equipamento, dificuldade): chip toca e filtra na hora, pill deslizando. Busca que abre é só pro texto livre.
- **Formulário/login**: campo nasce aberto, com rótulo. Lupa que vira campo em formulário só confunde.

## Como fazer

### Origem e geometria

- A lupa fica ancorada num canto fixo da linha do topo (normalmente à esquerda do campo que vai abrir, ou à direita se o campo cresce pra esquerda). Ao abrir, o campo cresce **a partir da posição da lupa**: `transform-origin` no lado da lupa, e a lupa desliza pra dentro do campo, virando o ícone interno dele — um elemento só mudando de forma, não dois elementos se substituindo com fade.
- Na prática: um contêiner com largura animada via `transform: scaleX()` a partir da origem (com o conteúdo interno contra-escalado ou revelado por `clip-path`, pra texto e ícone não deformarem), ou FLIP medindo posição inicial e final. **Não animar `width`/`height`/`left` direto** — isso força layout a cada frame e a lista de 684 por baixo engasga.
- O resto da linha (título, chips) sai com fade curto ou desliza pra fora do caminho; a lista abaixo **não pula**: o espaço do topo já está reservado, abrir a busca não empurra exercício nenhum.
- Botão de fechar (✕) aparece dentro do campo, no lado oposto à lupa, alvo mínimo de 48px. Com texto digitado, o ✕ limpa primeiro; vazio, fecha o campo.

### Timing e valores

- **Abrir:** 220–300ms, ease-out forte `cubic-bezier(.16,1,.3,1)`. Lupa desliza e campo cresce juntos, um movimento só — nada de lupa sumir, esperar, campo aparecer.
- **Fechar:** 60–75% do tempo de abrir (algo como 150–200ms), encolhendo de volta pra lupa. Saída mais rápida que entrada, sempre.
- **Foco imediato:** tocou na lupa, o campo já recebe foco e o teclado sobe junto com a animação — nunca esperar a animação terminar pra focar. No celular, foco tem que nascer do gesto do toque, senão o teclado não abre.
- **Digitação e filtro: zero animação.** Cada tecla filtra a lista na hora (busca local nos metadados, resposta imediata), sem debounce perceptível, sem fade na lista, sem item subindo. Resultado vazio mostra empty state desenhado ("nenhum exercício com esse nome" + limpar busca/filtros), nunca tela branca.
- **Interruptível:** tocou pra fechar no meio da abertura → encolhe do ponto atual. Transição, não keyframes travados.
- Placeholder curto e útil dentro do campo ("Buscar exercício…"), some ao digitar, nunca é o único rótulo: campo tem `aria-label` de verdade.

### Teclado e foco

- Desktop: atalho `/` ou `Ctrl+K` abre a busca já focada (fora de outro campo de texto). `Esc` limpa/fecha e devolve o foco pra lupa. `Enter` não é obrigatório pra filtrar — já filtrou digitando; se fizer algo, é confirmar o primeiro resultado, nunca recarregar a tela.
- Celular: teclado com tecla de busca (`inputmode`/`enterkeyhint="search"`), campo visível acima do teclado, lista rolável por baixo sem o campo fugir da tela.
- Lupa recolhida é botão de verdade: `aria-label="Buscar exercício"`, `aria-expanded` acompanhando aberto/fechado. Foco visível igual ao hover, alvo mínimo 48px mesmo recolhida.

### Reduced-motion

- Com `prefers-reduced-motion`: sem deslize nem crescimento. Campo aparece com fade ≤150ms (ou direto) já focado, lupa vira ícone interno sem viajar, fechar igual. Filtro continua instantâneo — isso nunca muda.

## Checklist de prova

- [ ] Vídeo curto/screenshot: lupa deslizando e virando o campo no mesmo lugar, sem piscar, sem trocar de elemento na cara da pessoa.
- [ ] Teclado sobe junto com a abertura no celular; dá pra digitar antes da animação acabar.
- [ ] Digitar filtra os 684 na hora, com e sem acento, PT e EN, sem botão de aplicar e sem animação na lista.
- [ ] Lista não pula nem empurra ao abrir/fechar; chips e título saem e voltam sem salto.
- [ ] Fechar encolhe de volta pra lupa, mais rápido que abrir; ✕ limpa com texto, fecha sem texto; `Esc` fecha e devolve foco.
- [ ] Busca sem resultado mostra empty state com limpar, nunca tela branca.
- [ ] Alvo da lupa e do ✕ com 48px+, ícone centralizado sem colidir com texto/placeholder.
- [ ] Reduced-motion ligado: fade curto, foco e filtro iguais, zero deslize.
- [ ] Console limpo e digitação sem travamento com a lista cheia.
