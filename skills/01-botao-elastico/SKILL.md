---
name: botao-elastico
description: Toggle liga/desliga em que a bolinha estica no caminho e encaixa redonda no fim. Usar em qualquer interruptor do app de academia (configurações, modo treino, filtros on/off).
---

# Botão elástico (toggle)

## O que é
Interruptor liga/desliga onde a bolinha não desliza rígida: ela estica na direção do movimento durante o trajeto e volta a ficar redonda ao encaixar no outro lado. Passa sensação de borracha, confirma o toque sem precisar de texto.

## Onde usar no app de academia
- Configurações: som do timer, vibração no fim do descanso, tela acesa durante o treino, modo escuro, economizar dados (3D só no toque).
- Filtro rápido on/off na biblioteca: "só sem equipamento", "só favoritos".
- Modo treino: descanso automático ligado/desligado.
- Qualquer estado binário que a pessoa alterna com uma mão, com pressa: o estica-e-encaixa confirma o novo estado de relance, sem ler.

## Onde NÃO usar
- Ação que não é liga/desliga (começar treino, concluir série, salvar): isso é botão normal, feedback scale 0,97 no pointerdown.
- Escolha entre 3+ opções (velocidade do 3D 0,5x/1x/1,5x, kg/lb em lista): usar segmented com pill deslizante.
- Onde o estado precisa ser lido de longe no meio do treino (série feita/falta): check grande + texto, nunca só um toggle pequeno.
- Toggle menor que 48px de altura de toque: na academia é dedo suado e uma mão só. Área tocável mínima 48px, mesmo se o desenho for menor.

## Como fazer
- Só `transform` e `opacity` (e cor de fundo do trilho). Nunca animar `width`/`left` da bolinha, nunca `transition: all`.
- Trajeto total: 220–280ms. A bolinha anda com `translateX` e estica com `scaleX` ao mesmo tempo: pico de esticada `scaleX(1.35)` por volta de 40–60% do caminho, voltando a `scaleX(1)` no encaixe. Encaixe com overshoot curto: passa 2–3px do ponto e assenta, sem quicar duas vezes.
- Easing: entrada forte `cubic-bezier(.16,1,.3,1)` pro deslocamento; o `scaleX` acompanha com curva espelhada (estica rápido, relaxa no fim). Nada linear.
- Feedback no `pointerdown`, não no clique: trilho muda de cor na hora (optimistic), bolinha já sai do lugar. Estado salva depois, sem travar a animação.
- Interruptível: tocou de novo no meio do trajeto, inverte a partir da posição e da velocidade atuais — nunca reinicia do zero nem espera terminar.
- Cor com significado: ligado = acento do app (verde-lima), desligado = neutro grafite. Nunca só cor: posição da bolinha + rótulo de texto ao lado ("Vibração" + estado legível).
- Acessibilidade: é um `switch` de verdade (`role="switch"`, `aria-checked`), foco de teclado visível com o mesmo visual do toque, Enter/Espaço alterna.
- Reduced-motion: sem esticada nem overshoot; bolinha troca de lado com fade ≤150ms ou direto, estado continua óbvio.

## Checklist de prova
- [ ] Toque rápido 5x seguidas: alterna todas, sem travar no meio nem pular posição.
- [ ] Bolinha estica no caminho e termina redonda, encaixada, sem sobrar deformação parada.
- [ ] Área de toque ≥48px testada com o polegar, uma mão, no celular (não só mouse no PC).
- [ ] Estado dá pra ler de relance: cor + posição + rótulo, sem depender só da cor.
- [ ] Teclado: foco visível, Espaço alterna, leitor de tela anuncia ligado/desligado.
- [ ] Reduced-motion ligado: troca sem esticar, continua clara.
- [ ] Console limpo e nenhum layout pulando ao alternar (só transform/opacity).
