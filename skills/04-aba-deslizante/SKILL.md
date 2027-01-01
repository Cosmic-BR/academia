---
name: aba-deslizante
description: Indicador de aba/segmented que desliza até a opção escolhida, com a frente chegando primeiro e o resto acompanhando (esticada elástica). Use ao trocar de aba, filtro segmentado ou período; nunca piscar o indicador de um lado pro outro.
---

# Aba deslizante

## O que é

Ao trocar de opção, a pill/indicador ativo não some de um lado e aparece do outro: ele **desliza** até a nova opção. O truque que dá vida: a borda da frente (na direção do movimento) sai primeiro e chega antes; a borda de trás vem depois, então a pill estica um pouco no caminho e encaixa no tamanho final. É o mesmo princípio do botão elástico, aplicado ao indicador.

Serve pra qualquer controle de opções lado a lado: abas, segmented control, seletor de período, chips com um ativo.

## Onde usar no app de academia

- **Barra inferior mobile** (Hoje, Exercícios, Treino, Histórico): o indicador da aba ativa desliza entre as 4 abas.
- **Segmented de período** no Histórico: Semana / Mês / Ano.
- **Filtros segmentados** na biblioteca quando for escolha única (ex.: Todos / Favoritos / Meus treinos) e seletor de velocidade do 3D (0,5x / 1x / 1,5x).
- Desktop: mesmo comportamento na sidebar/segmented — um padrão só no app inteiro.

## Onde NÃO usar

- Chips de filtro múltiplo (músculo + equipamento ao mesmo tempo): ali cada chip liga/desliga no lugar, sem pill viajando.
- Lista de exercícios filtrando: isso é FLIP de itens (280–360ms), outra skill; não confundir.
- Troca de tela inteira: a tela entra com fade + 8px em 220–300ms; quem desliza é só o indicador, não a página atrás dele (nada de arrastar a tela junto).
- Se as opções mudam de quantidade/largura a cada render (lista dinâmica), medir de novo antes de animar — se não dá pra medir com certeza, trocar seco é melhor que deslizar pro lugar errado.

## Como fazer

- **Medir, não chutar:** pegar posição e largura da opção destino (`offsetLeft`/`offsetWidth` ou `getBoundingClientRect`) e animar a pill absoluta por cima da trilha. Nada de percentual fixo por índice — aba com nome maior tem largura maior.
- **Só `transform` e `opacity`:** mover com `translateX` e esticar com `scaleX` (origem na borda de trás), nunca animar `left/width`. A pill tem a largura final; o esticamento é escala temporária.
- **Frente primeiro, resto atrás:** duas fases curtas dentro do mesmo movimento:
  1. A borda da frente avança rápido — a pill estica até ~**1,15–1,3x** da largura (teto: não passar da opção vizinha).
  2. A borda de trás alcança e a pill assenta em `scaleX(1)` na posição final, com um overshoot mínimo ou nenhum — encaixe limpo, sem balançar.
  Na prática: `translateX` com ease-out forte e `scaleX` subindo nos primeiros ~40% do tempo e voltando no resto. Indo pra esquerda, espelhar (frente é a borda esquerda).
- **Timing:** total **200–250ms**, ease-out forte `cubic-bezier(.16,1,.3,1)`. Distância maior (aba 1 → aba 4) pode ir até ~300ms; vizinha fica em ~200ms. Nunca ease-in, nunca linear, nunca bounce de desenho animado.
- **Texto não deforma:** os rótulos das opções ficam fora da pill (camada acima), só a cor do rótulo ativo muda — de preferência quando a pill chega, ou com fade curto de 120–150ms. Letra esticando junto reprova.
- **Interruptível:** tocar em outra aba no meio do deslize redireciona a pill da posição atual pra novo destino, sem voltar ao início e sem salto. A troca de conteúdo acontece na hora do toque (optimistic), não espera a pill chegar.
- **Primeira renderização:** pill já nasce na aba ativa, sem deslizar vindo de fora da tela.
- **Redimensionou/girrou o celular:** recalcular posição sem animação (troca seca), pra pill não ficar torta sobre a aba errada.
- **`prefers-reduced-motion`:** sem deslize nem esticamento — indicador troca com fade ≤150ms ou seco.
- **Acessibilidade:** aba ativa indicada também por texto/peso e `aria-selected`, nunca só pela pill colorida; alvo de toque de cada aba ≥48px de altura.

## Checklist de prova

- [ ] Trocar de aba vizinha e de aba distante (1→4): pill desliza, estica leve no caminho e encaixa exata sobre a opção, sem sobrar nem faltar.
- [ ] Nenhum frame com a pill piscando/sumindo ou o rótulo deformado.
- [ ] Tocar em outra aba no meio do movimento: redireciona suave, conteúdo troca na hora.
- [ ] Girar o celular / mudar largura: pill continua alinhada na aba ativa.
- [ ] Abrir o app: pill já está na aba certa, sem animação de entrada dela.
- [ ] Com reduced-motion: troca sem deslize.
- [ ] Screenshot conferido: pill não cobre ícone/rótulo vizinho e o ativo se lê sem depender só da cor.
