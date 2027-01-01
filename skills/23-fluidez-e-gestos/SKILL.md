---
name: fluidez-e-gestos
description: Gesto que acompanha o dedo, spring physics, interrupção e feedback tátil no Kargal — complemento da skill 11 (timings). Use em arrastar sheet, swipe em exercício/série, slider de carga/descanso, girar o 3D e qualquer animação que a pessoa possa pegar no meio.
---

# Fluidez e gestos — dedo manda, física continua

A skill 11 fecha os timings. Esta fecha o **gesto**: interface fluida é a que se comporta como objeto físico — responde na hora, acompanha o dedo colado, carrega o embalo ao soltar e pode ser agarrada e revertida a qualquer instante.

## Gesto 1:1 com o dedo

- Arrastou, andou **exatamente** o que o dedo andou, sem atraso nem suavização por cima (sheet, card, slider, câmera 3D). Respeitar o ponto onde pegou: se pegou 20px abaixo da borda, continua 20px abaixo — nada de pular pro centro do dedo.
- Registrar histórico curto de posição/tempo dos últimos ~5 `pointermove` (ou 100ms) pra saber a **velocidade** ao soltar. Sem velocidade registrada, não há handoff.
- Direção trava cedo: passou de 8–10px, o gesto é horizontal OU vertical, e o outro eixo para de responder (swipe não rola a lista junto).
- Borda com resistência (rubber band): passou do limite, o elemento anda só ~30–40% do excesso e volta ao soltar. Nunca parede seca, nunca passar livre.

## Soltou: velocity handoff + projeção de embalo

- Ao soltar, a animação continua **na velocidade exata do dedo** (px/s) como velocidade inicial do spring. Costura visível entre arrastar e animar = reprova.
- Decisão por projeção, não só posição: projeta onde o embalo pararia (`posição + velocidade × ~0,25s`) e escolhe o destino (abrir/fechar, próximo/anterior) por esse ponto. Flick rápido de 30px fecha a sheet; arrasto lento até 40% e solta, volta.
- Limiar prático: velocidade >~500px/s na direção = completa a ação mesmo com pouco deslocamento; abaixo disso, vale a posição projetada.

## Spring com valores (massa 1, não inventar outros)

| Uso no Kargal | stiffness | damping | Sensação |
|---|---|---|---|
| Press de botão/toggle | 500–550 | 30–35 | ~120ms, sem quicar |
| Sheet/menu voltando ao lugar | 300 | 30–35 | Desliza e assenta, overshoot ≤2% |
| Card/exercício dispensado ou snap | 300 | 25 | Suave, overshoot pequeno |
| Concluir treino / badge (raro) | 400 | 15 | Quica de propósito, só aqui |
| Tela cheia / transição grande | 200 | 20–25 | Calmo, sem overshoot |

Regra: damping ratio ζ = damping ÷ (2×√stiffness). ζ≈1 assenta sem passar do alvo; ζ 0,7–0,9 passa um pouquinho e volta (vivo); ζ<0,5 é brinquedo — proibido fora da comemoração. Spring de gesto **nunca** é CSS transition/keyframes: eles não aceitam ser agarrados no meio nem herdam velocidade.

## Interrupção é regra, não exceção

- Toda animação pode ser interrompida e revertida a qualquer momento. **Nunca travar o toque durante transição** (nada de overlay invisível "esperando animar").
- Ao interromper, a nova animação parte do **valor atual na tela**, nunca do alvo antigo. Reverteu no meio: mistura a velocidade, não corta pra zero.
- Trocar de aba/exercício rápido 5x seguidas: a interface acompanha sem fila de animações atrasadas — último toque manda, os anteriores morrem.

## Feedback tátil (vibração curta, com significado)

- `navigator.vibrate(10)` — encaixou no snap, trocou de aba arrastando, slider cruzou um degrau (kg/descanso).
- `navigator.vibrate([15,40,15])` — série concluída / descanso acabou (junto do som se ligado).
- Nada de vibrar em rolagem, digitação ou toque comum. Vibração é confirmação física, não enfeite. Respeitar desligado nas configurações e `prefers-reduced-motion`.

## Orçamento de frame (60/120fps)

- 60fps = 16,7ms por frame; 120fps = 8,3ms. Gesto e animação só mexem em `transform`/`opacity` (compositor), zero leitura de layout (`offsetWidth` etc.) dentro do `pointermove`.
- Trabalho pesado (salvar, filtrar 684, carregar 3D) fora do caminho do gesto: agenda pra depois do frame, nunca no meio do arrasto.
- Testar em 60Hz de verdade (celular comum), não só no monitor 120Hz do PC: spring bom fica bom nos dois porque é física por tempo, não por frame.

## Percepção de velocidade

- Todo toque ganha resposta visível em **<100ms** (nem que seja só "ouvi"): abaixo disso parece instantâneo, acima a pessoa percebe o vão.
- 100ms–1s: estado no próprio elemento (pressed/loading inline). >1s: skeleton no formato final. >10s: progresso com estimativa. Spinner antes de 300ms é ansiedade, não feedback — espera um pouco antes de mostrar.
- Optimistic só em ação reversível e quase sempre certa (check de série, favoritar): mostra feito na hora, salva atrás, se falhar desfaz e avisa. Nunca em excluir conta/pagar.

## Checklist de prova

- [ ] Sheet/card acompanha o dedo 1:1, respeitando onde pegou, sem atraso
- [ ] Flick rápido fecha/abre; arrasto lento e solta volta — decisão por projeção testada dos dois jeitos
- [ ] Agarrar a sheet no meio da animação e reverter: sem salto, sem corte de velocidade
- [ ] Toque nunca travado durante transição; 5 trocas rápidas seguidas sem fila atrasada
- [ ] Borda com resistência ~30–40% e volta sozinha
- [ ] Vibração só em snap/série/descanso, curta, desligável
- [ ] Arrasto sem engasgo em 60Hz no celular real; nenhum layout lido no pointermove
- [ ] Resposta visível <100ms em todo toque; skeleton só depois de ~300ms de espera real

## Fontes

- Apple, Designing Fluid Interfaces (WWDC 2018), traduzido pra web — gesto, interrupção, velocity handoff: https://meloskill.com/skills/apple-design/
- Spring physics: stiffness/damping/mass e presets: https://github.com/gotechtrix/claude/blob/HEAD/plugins/react-animation-studio/skills/spring-physics/SKILL.md
- Tokens de spring com valores por papel (press/pop/dialog): https://agskills.dev/imskyleen/animate-ui/animate-ui?file=references%2Ftokens.md
- Damping ratio ζ e quando quicar: https://github.com/hegemonart/get-design-done/blob/HEAD/reference/motion-advanced.md
- Limites de percepção 100ms/1s/10s e feedback: https://github.com/rastian/interaction-design-skills/blob/HEAD/reference/response-time.md
- Perceived performance e optimistic UI: https://www.hesham.us/design-for-developers/perceived-performance
