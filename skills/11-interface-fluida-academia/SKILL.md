---
name: interface-fluida-academia
description: Contrato de fluidez do app de academia — timings com números fechados, o que nunca anima, proibições de código, anti-cara-de-IA e um canvas 3D só. Use em qualquer tela, animação, transição ou componente visual do app.
---

# Interface fluida — app de academia

Regra-mãe: **frequência manda**. O que a pessoa vê 100x por dia (check de série, +/− de kg) é instantâneo ou quase. Animação bonita fica pro raro (entrar no 3D, concluir treino). Fluidez não é animar tudo — é responder na hora e animar só o que explica alguma coisa.

## Contrato de timings (números fechados, não inventar outros)

| Situação | Regra |
|---|---|
| Toque em botão | Feedback no `pointerdown` (não esperar soltar): `scale(0.97)` em 90–120ms |
| Hover (só onde há mouse de verdade) | 150–200ms, sobe no máx. 2px + borda acende. Nunca é o único caminho pra uma ação |
| Entrada de tela | 220–300ms, fade + desloca 8px, ease-out forte `cubic-bezier(.16,1,.3,1)` |
| Lista entrando | Stagger 35–50ms só nos 8 primeiros itens, teto ~300ms; o resto aparece direto |
| Filtro/busca na biblioteca | Itens reposicionam com FLIP em 280–360ms, sem piscar nem recarregar a lista |
| Sheet/modal | 200–250ms, `scale(0.97→1)` + fade; saída em 60–75% desse tempo. Sheet segue o dedo ao arrastar |
| Aba ativa / segmented | Pill desliza (FLIP 200–250ms), nunca pisca de um lado pro outro |
| Check de série | Instantâneo (optimistic): marca na hora, salva depois; morph no lugar, sem toast |
| Número kg/reps no +/− | Troca seca, sem animação; fonte tabular pra não pular de largura |
| Timer de descanso | Anel via `transform`, número tabular; linear só aqui e em barra de progresso |
| Câmera 3D | Inércia com amortecimento ao soltar; ângulo pronto voa 500–700ms ease-in-out; giro automático para ao tocar e só volta após ~3s parado |
| Movimento do exercício 3D | Ease-in-out por repetição (acelera/desacelera como corpo real), pausa curta no pico da contração. Nunca linear robótico |

## O que NUNCA anima

- Busca e digitação: resultado aparece na hora, sem fade por item.
- Ação de teclado: resposta seca.
- Scroll: nunca sequestrar, nunca card subindo/fade-up toda vez que rola a página.
- Fundo: sem blob, partícula, glow ou gradiente se mexendo.
- Logo: sem loop de brilho/pulse infinito.
- Segundos do timer pulando, número contando sem necessidade.
- Hover-scale em tudo, pulse infinito em botão, stagger na lista inteira de 684 itens.

## Proibições de código (reprova na revisão)

- `transition: all` — proibido. Declarar só `transform`, `opacity` e `border-color`.
- Animar `width`, `height`, `top`, `left` — proibido. Só `transform` e `opacity`.
- Ease-in em entrada — proibido. Entrada é ease-out forte; saída mais curta que a entrada.
- `scale(0)` — proibido. Começa em 0,95–0,97.
- Modal pra tudo — proibido. Modal só pra decisão bloqueante (descartar treino). Detalhe é sheet ou página; confirmação simples é morph no lugar; toast só depois de modal.
- Spinner eterno / tela branca sem estado — proibido. Toda tela nasce com 4 estados desenhados: carregando, vazio, erro, com conteúdo. Offline é o quinto estado onde couber.
- Gráfico sem eixo e sem número — proibido. Barra/linha simples com grade + números, ou não entra.
- Timer que conta ticks e reseta ao minimizar — proibido. Timer calcula por relógio real (timestamp de fim), estado do treino persiste ao fechar/reabrir.

## Um canvas 3D só (performance = fluidez)

- **Um único canvas 3D no app inteiro**, reaproveitado ao trocar de exercício. Nunca um canvas por card, nunca 684 players vivos.
- Biblioteca de 684 exercícios: lista empilhada virtualizada (só renderiza o que está na tela), miniatura estática leve, busca/filtro instantâneos sem botão "aplicar".
- Player pausa quando sai da tela ou a aba some (`IntersectionObserver` + `visibilitychange`). Nada de GPU gastando à toa.
- DPR limitado (máx. 2, menos em celular fraco). Qualidade baixa sozinha em aparelho fraco: 30fps estáveis valem mais que 60 travando.
- Modelo carrega sob demanda com placeholder do tamanho final (zero salto de layout). Metas: primeiro 3D <2s no 4G; troca de exercício <500ms em cache; ≥30fps no celular do Goenji girando; memória do player <150MB; catálogo de metadados <1MB; exercício <200KB comprimido; corpo <3MB uma vez em cache. Nunca baixar o catálogo inteiro (~300MB) de uma vez.
- Se o 3D falhar: imagem 2D do exercício + texto. Nunca tela branca.
- Trocar de exercício libera a memória de GPU do anterior — troca repetida não pode vazar memória nem esquentar o celular.

## Anti-cara-de-IA (identidade)

Banido: gradiente roxo-azul, texto em gradiente, glassmorphism, glow neon, orb/blob de fundo, card dentro de card, 684 cards idênticos com borda, tudo arredondado igual, eyebrow em caps em todo título, numeração "01 // 02 //", emoji como ícone. Três desses juntos = refaz, não remenda.

No lugar:
- Grafite/preto chapado de fundo, superfícies sólidas separadas por borda hairline (não sombra colorida).
- **Um acento só** (verde-lima sinal, <8% da tela = ação principal/feito). Cor é significado: âmbar = descanso, vermelho só no músculo destacado do 3D e em erro.
- Tipografia com dois papéis: display condensada e pesada pra título e número grande (timer, kg, reps), texto limpo pro resto. Números sempre tabulares.
- Assinatura do produto, não enfeite: o boneco 3D com o músculo aceso + mapa muscular pra filtrar. Um momento-assinatura só, resto contido.
- Ícones: uma família só, mesmo traço, sempre com rótulo de texto, **centralizados e sem colidir** com outros elementos (gate obrigatório antes de entregar).
- Home é app, não landing page: treino de hoje + um botão gigante. Sem hero "Transforme seu corpo", sem grade de 6 cards de métrica, sem gráfico decorativo.
- Teste do tribunal: encolher a tela a blocos preto-e-branco — se poderia ser qualquer app genérico, é slop e volta. Julgar por screenshot real, nunca pelo código.

## Reduced-motion

`prefers-reduced-motion`: tudo vira fade ≤150ms, 3D não gira sozinho, nenhum conteúdo some por causa disso. A versão sem movimento continua completa e legível.

## Checklist de prova

- [ ] Toque responde no `pointerdown` com scale 0,97 em 90–120ms (testado com dedo, não só mouse)
- [ ] Nenhum `transition: all`, nenhuma animação de width/height/top/left, nenhum ease-in de entrada, nenhum `scale(0)` no código (busca no projeto)
- [ ] Entrada de tela, sheet, pill de aba e filtro dentro dos timings da tabela
- [ ] Check de série instantâneo, sem toast; kg/reps troca seca e não pula de largura
- [ ] Um canvas 3D só: abrir vários exercícios seguidos não cria canvas novo, não vaza memória, não esquenta o celular
- [ ] 3D pausa fora da tela/aba oculta; ≥30fps girando no celular real; troca <500ms em cache
- [ ] Lista de 684 rola sem travar e busca responde na hora, sem fade por item
- [ ] Toda tela com estados carregando/vazio/erro/conteúdo desenhados (screenshot de cada um)
- [ ] Screenshot real celular + PC conferido: ícones centralizados, sem colisão, sem nenhum item da lista banida
- [ ] Reduced-motion ligado: fade ≤150ms, 3D parado, nada quebrado
- [ ] Console sem erro durante navegação completa pelas 5 telas
