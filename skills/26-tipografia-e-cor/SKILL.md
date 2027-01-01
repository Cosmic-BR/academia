---
name: tipografia-e-cor
description: Tipografia e cor do Kargal — escala fechada, número de carga/rep mandando na tela, dark mode de verdade sem slop e contraste mínimo medido. Use em toda tela, número, timer e escolha de cor do app.
---

# Tipografia e cor

Hierarquia se faz com tamanho e peso primeiro. Cor é o último recurso, não o primeiro. Se a tela não funciona em preto e branco, cor não salva.

## Escala de fonte (fechada, fora dela não usa)

Uma família só, com personalidade de academia e número legível em celular comum. Pesos: 400, 600, 800. Nada de 5 pesos diferentes.

| Papel | Tamanho | Peso | Uso |
|---|---|---|---|
| Número-herói | 48–64px | 800 | carga/rep da série atual, timer de descanso |
| Número-chave | 28–36px | 800 | recorde, volume, tempo total |
| Título da tela | 24–28px | 800 | nome da tela/treino |
| Nome do exercício | 18–20px | 600 | lista e tela de treino |
| Corpo/input | 16px | 400 | texto e campo (input nunca abaixo de 16px, senão o celular dá zoom sozinho) |
| Apoio | 14px | 400 | última carga, observação |
| Rótulo | 12px | 600 | unidade (kg, reps), etiqueta — caixa alta com espaçamento leve |

- Altura de linha: 1,4–1,5 no texto, 1,0–1,1 no número-herói.
- Um número-herói por tela. Se tudo é grande, nada manda.

## Número manda

- Carga, rep, série e timer são o conteúdo principal: maior elemento da tela de treino, lido a um braço de distância, mão suada, olho cansado.
- `font-variant-numeric: tabular-nums` em todo número que muda ou alinha (carga, rep, timer, histórico). Sem isso o 1 é mais estreito que o 8 e o número pula de largura a cada troca — timer 09:59 → 10:00 treme.
- Unidade menor que o número e colada nele: `80` grande + `kg` em 14px. Nunca unidade do mesmo tamanho competindo.
- Sem `.0` inútil: 80 kg, não 80,0 kg. Fração de verdade fica: 2,5 kg.
- Número alinhado à direita em coluna/histórico, pra comparar de relance.

## Cor: dark mode de verdade

Dark mode não é inverter o claro. É paleta própria, medida par a par.

- Fundo **não** é preto puro `#000` com texto branco puro `#FFF`: isso brilha e cansa (halação). Base em cinza bem escuro, texto off-white.
- Elevação por claridade, não por sombra (sombra some no escuro): quanto mais perto da pessoa, mais claro o fundo.
  - `--fundo: #121212` — tela
  - `--superficie: #1D1E22` — card, item de lista, input
  - `--superficie-2: #26272C` — menu, folha inferior, barra
  - `--texto: #E6E7EB` — principal
  - `--texto-apoio: #A6A8B0` — secundário (conferir contraste em cada superfície)
  - `--borda: rgba(255,255,255,0.10)` — fio de separação
- Uma cor de ação só, sólida, identidade do Kargal (nada de Cosmic, nada de gradiente roxo-azul, glow ou glass — skill 15). No escuro ela clareia e dessatura um pouco em relação ao claro, senão vibra. Texto sobre ela é escuro se isso passar no contraste.
- Regra 60/30/10: 60% neutro escuro, 30% superfície/texto, 10% cor de ação. Cor de ação em tudo = cor de ação em nada.
- Cor de estado (feito, recorde, erro, descanso acabando) sempre acompanhada de texto ou ícone. Nunca só cor: quem não distingue cor tem que entender igual.
- Tokens por papel (`--fundo`, `--texto`, `--acao`), nunca hex solto espalhado no código. Claro e escuro são conjuntos separados de token, não inversão automática.
- Tema segue o sistema (`prefers-color-scheme`) com opção claro/escuro/sistema salva, aplicada antes da primeira pintura — abrir o app nunca pisca branco.

## Contraste mínimo (medido, não no olho)

- Texto normal: **≥ 4,5:1** contra o fundo onde ele está.
- Texto grande (≥24px, ou ≥18,5px em negrito): **≥ 3:1**.
- Ícone, borda de input, foco, linha de gráfico: **≥ 3:1**.
- Vale pra placeholder, texto de apoio e estado desabilitado que ainda precisa ser lido. Cinza apagado "elegante" que reprova é slop.
- Conferir cada texto em cada superfície que ele toca (card é mais claro que o fundo, o contraste muda). 4,49:1 reprova, não arredonda.

## Checklist de prova

- [ ] Só tamanhos da escala, só pesos 400/600/800, uma família
- [ ] Um número-herói por tela, lido a um braço de distância no celular real
- [ ] `tabular-nums` em carga/rep/timer/histórico; timer não treme ao contar
- [ ] Fundo não é `#000`, texto não é `#FFF`, elevação por claridade
- [ ] Uma cor de ação sólida, sem gradiente/glow/glass, dentro dos 10%
- [ ] Contraste medido com ferramenta: texto ≥4,5:1, grande/ícone ≥3:1, em cada superfície
- [ ] Estado nunca só por cor; tema sem piscar branco ao abrir

## Fontes

- https://saurabhyadav.design/blog/color-and-typography-for-apps/
- https://github.com/danielbsimpson/fitness-tracker-dashboard/issues/32
- https://ngsang.app/blog/mobile-dark-mode-ui-design/
- https://lucky.graphics/learn/dark-mode-design-guide-2026/
- https://ffstudios.io/blog/dark-mode-design
- https://www.bjrn.llc/blog/tabular-nums-usage-and-comparison
