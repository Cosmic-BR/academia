---
name: balao-com-peso
description: Slider cujo balão de valor inclina conforme a velocidade do arrasto, com teto de inclinação e spring que assenta sem tremer. Use em sliders do app de academia (descanso, velocidade do 3D, esforço) quando o valor precisa ser lido durante o arrasto.
---

# Balão com peso

## O que é

Ao arrastar um slider, o balãozinho que mostra o valor (ex.: "90s", "0,5x") não anda duro e reto: ele inclina para o lado do movimento, proporcional à velocidade do dedo. Arrastou rápido, inclina mais; parou, ele volta ao prumo com um balanço curto de mola e assenta. A sensação é de objeto com peso pendurado no polegar, não de etiqueta colada na tela.

O valor em si nunca atrasa por causa da animação: o número é o do dedo, na hora. Só o balão inclina.

## Onde usar no app de academia

- **Tempo de descanso** nas configurações do treino/exercício (30s–180s): é o slider que a pessoa mais ajusta e precisa ler o número enquanto arrasta.
- **Velocidade do boneco 3D** (0,5x / 1x / 1,5x) se um dia virar slider contínuo em vez de botões.
- **Esforço percebido / RIR** ao fechar a série, se for slider: inclinação reforça "peso" do esforço.
- Qualquer slider raro, de configuração, onde ler o valor no meio do arrasto importa.

## Onde NÃO usar

- **Kg e reps no modo treino**: lá é botão +/− grande, número troca seca e tabular (regra do roadmap). Slider com balão no meio da série é lento e erra com dedo suado.
- Slider que a pessoa usa 100x/dia: frequência manda, animação some.
- Lista, busca, scroll: nada de inclinar card ou linha seguindo velocidade. Isso é enfeite e vira enjoo.
- Se o balão tapar o valor ou sair da tela nas pontas do slider: primeiro resolve a posição (clamp nas bordas), senão não usa.

## Como fazer

Física simples, sem biblioteca: spring sobre o ângulo, velocidade do dedo como entrada.

1. **Medir a velocidade**: a cada `pointermove`, velocidade = Δx / Δt (px/ms), suavizada (média móvel, ex.: `v = v*0.7 + vNova*0.3`) pra não pular com ruído do toque.
2. **Ângulo alvo proporcional, com teto**: `alvo = clamp(v * 14, -12°, +12°)`. Arrastar devagar inclina quase nada; rápido bate no teto de 12°. Nunca passar disso — mais que 12° o número fica ilegível e vira palhaçada.
3. **Spring pro ângulo**: rigidez ~180, amortecimento ~16, massa 1 (leve e rápido, é um balão, não um objeto grande). Overshoot pequeno ao parar é bem-vindo; se passar de ~3° pro outro lado, amortecimento tá baixo demais.
4. **Assentar e parar de verdade**: quando |ângulo| < 0,1° e |velocidade angular| < 0,1°/frame, zera e cancela o `requestAnimationFrame`. Nada de tremer pra sempre nem loop rodando à toa gastando bateria.
5. **Origem da rotação**: `transform-origin` na ponta de baixo do balão (onde ele encosta no polegar do slider), não no centro. É isso que vende o "pendurado".
6. **Só transform**: `rotate()` no balão, posição por `translateX` seguindo o thumb. Nunca animar `left`/`top`/`width`. Número com largura tabular pra não pular de tamanho enquanto muda.
7. **Soltar o dedo**: balão volta ao prumo pelo mesmo spring e some com fade ≤150ms (ou fica, se a tela pede valor sempre visível). Interromper no meio (tocar de novo) continua da velocidade atual, sem tranco.
8. **Reduced-motion** (`prefers-reduced-motion`): inclinação desligada, balão reto, só fade ≤150ms. O slider funciona igual, sem o balanço.

Alvo de toque do thumb mínimo 48px, mesmo que o desenho seja menor — mão suada, uma mão só.

## Checklist de prova

- [ ] Arrastar devagar: inclina quase nada; arrastar rápido: inclina até o teto de 12° e não passa.
- [ ] Parar o dedo no meio: balão volta ao prumo em <400ms, com no máximo um overshoot pequeno, e para — sem tremor contínuo.
- [ ] Número legível o tempo todo, tabular, sem pular; valor bate com a posição do dedo, sem atraso.
- [ ] Nas pontas do slider o balão não sai da tela nem tapa o valor.
- [ ] Soltar e tocar de novo no meio do balanço: sem tranco, continua de onde estava.
- [ ] Reduced-motion ligado: balão reto, slider 100% usável.
- [ ] Testado no celular com uma mão: thumb ≥48px, arrasto não briga com o scroll da página (`touch-action: none` no slider).
- [ ] Console limpo e nenhum `requestAnimationFrame` rodando depois que assentou.
