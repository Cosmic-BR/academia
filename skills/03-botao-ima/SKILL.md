---
name: botao-ima
description: Botão principal que se desloca um pouco na direção do cursor quando o mouse se aproxima. Use só no desktop, só no CTA principal de uma tela; nunca no celular (não existe hover) e nunca em botão de ação repetida.
---

# Botão ímã

## O que é

Quando o cursor chega perto do botão, o botão anda alguns pixels na direção dele, como se fosse atraído. Ao sair da área, volta pro lugar com suavidade. É um enfeite de desktop: chama o olho pra ação principal sem mudar layout, tamanho nem área de clique.

**Atenção — celular não tem isso.** No toque não existe "chegando perto": o dedo ou encostou ou não encostou. O app é celular primeiro, uso com uma mão na academia, então esta skill é exceção de PC. No mobile o botão fica parado, grande (56–64px), na zona do polegar, com feedback no toque (scale 0,97 em 90–120ms). Nada de simular ímã com toque ou arrasto.

## Onde usar no app de academia

- Só no **CTA principal** de uma tela no desktop: "Começar treino" na tela Hoje, "Adicionar ao treino" no detalhe do exercício, "Salvar treino" ao montar a ficha.
- Um botão ímã por tela, no máximo. Se tudo atrai, nada atrai.
- Telas de consulta/montagem no PC (montar treino, biblioteca), onde a pessoa está com calma e mouse na mão.

## Onde NÃO usar

- **Celular/tablet de toque** — sem hover, o efeito não existe; não inventar substituto.
- Botões de ação repetida ou urgente: concluir série, +/− de kg/reps, pular descanso, check. Frequência manda: visto 100x/dia = instantâneo e parado. Botão que foge/andando na hora de registrar série é defeito, não fluidez.
- Botões destrutivos (excluir, descartar treino) — nada de atrair clique pra ação perigosa.
- Lista, card, chip de filtro, aba — ímã é só do CTA principal.
- Perto de borda da tela onde o deslocamento possa empurrar o botão pra fora ou por cima de outro elemento (ícone/elemento colidindo reprova).

## Como fazer

- **Só com mouse de verdade:** ativar apenas sob `@media (hover: hover) and (pointer: fine)`. Fora disso, nem registrar o listener.
- **Área de atração contida:** só quando o cursor está a até ~80px da borda do botão (ou dentro de uma zona invisível de ~1,4x o tamanho dele). Longe disso, botão parado — não perseguir o mouse pela tela.
- **Força contida:** deslocamento máximo de **6–8px** em cada eixo, proporcional à distância (quanto mais perto, mais anda, com teto). O rótulo interno pode andar um pouco menos (4–5px) pra dar profundidade, nunca mais que o botão.
- **Só `transform: translate3d(...)`** — nunca `top/left/margin`, nunca mudar largura/altura, nunca `transition: all`. A área clicável real não muda de lugar no layout; o clique continua acertando.
- **Seguir o cursor:** atualizar via `requestAnimationFrame` com interpolação (lerp ~0,15–0,2 por frame) em vez de colar na posição do mouse — movimento com inércia curta, sem tremida. Sem listener pesado: um handler por botão ímã (é um por tela).
- **Voltar ao sair:** `mouseleave` da zona → volta a `translate3d(0,0,0)` em **250–350ms** com ease-out forte `cubic-bezier(.16,1,.3,1)`. Interruptível: se o cursor voltar no meio da volta, retoma da posição atual, sem salto.
- **Clique não espera animação:** o clique funciona em qualquer posição do deslocamento; feedback de press continua scale 0,97 em 90–120ms, somando com o translate (não substituir um pelo outro).
- **Foco por teclado:** sem deslocamento; foco visível normal (outline/anel). Ímã nunca é o único sinal de que o botão é clicável.
- **`prefers-reduced-motion`:** desligar o ímã por completo — botão parado, só o hover comum de 150–200ms (borda acende, sobe ≤2px) ou nem isso.

## Checklist de prova

- [ ] No celular (toque), o botão não se mexe em nenhum momento e continua 56–64px na zona do polegar.
- [ ] No PC, aproximando o mouse devagar: o botão anda no máximo 6–8px na direção do cursor, sem tremer e sem colidir com vizinho.
- [ ] Afastando o mouse: volta ao lugar em ~300ms, suave, e reentrar no meio da volta não dá salto.
- [ ] Clicando com o botão deslocado: acerta de primeira, sem precisar mirar de novo.
- [ ] Só um botão ímã na tela; concluir série, +/− e excluir estão parados.
- [ ] Com reduced-motion ligado: nenhum deslocamento.
- [ ] Screenshot desktop conferido: botão deslocado não cobre texto/ícone de outro elemento.
