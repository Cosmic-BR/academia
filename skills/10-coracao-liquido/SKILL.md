---
name: coracao-liquido
description: Ícone que enche como copo de líquido, com superfície balançando até assentar, para confirmar favoritar exercício ou concluir treino no app de academia. Uso raro e pontual, nunca enfeite repetido.
---

# Coração líquido

## O que é

Ao favoritar, o coração não troca de cor de uma vez: ele enche de baixo pra cima como um copo, com a superfície do "líquido" ondulando enquanto sobe, balança um pouco quando chega no topo e assenta cheio. Desfavoritar esvazia pelo mesmo caminho, ao contrário.

É confirmação com sensação física: a pessoa vê o estado mudar e entende que gravou, sem toast, sem modal. O estado muda na hora (optimistic); o líquido é só a leitura visual disso.

## Onde usar no app de academia

- **Favoritar exercício** na tela do exercício 3D e na lista de favoritos: é ação rara, afetiva, merece o momento.
- **Concluir o treino** (tela de resumo): o mesmo enchimento pode marcar o fechamento — ex.: um ícone de chama/troféu enchendo uma vez ao abrir o resumo. Uma vez só, não em loop.
- No máximo esses dois lugares. Se aparecer um terceiro, um dos três sai.

## Onde NÃO usar

- **Check de série**: visto dezenas de vezes por treino. Lá é morph seco e instantâneo (regra do roadmap). Líquido balançando a cada série atrasa e irrita.
- Toda linha da lista de 684 exercícios animando ao rolar, favoritar em massa, ou qualquer repetição em série.
- Botão principal, aba, timer de descanso, número de kg/reps: nada disso enche.
- Como loading: líquido subindo sem relação com progresso real é mentira visual. Carregando é outra skill.
- Se o coração virar mascote pulando na home ou logo animada em loop: cortou. Um momento-assinatura só, o resto contido.

## Como fazer

Um ícone só, SVG com máscara: o contorno do coração é a máscara, dentro um retângulo/onda que sobe.

1. **Estrutura**: SVG do coração como `clipPath`; dentro, um grupo com a superfície ondulada (path senoidal ou dois arcos) + corpo preenchido abaixo dela. A cor é chapada (acento do app), sem gradiente — gradiente dentro do coração é cara de IA.
2. **Enchimento**: nível sobe de 0% a 100% em ~450–600ms com ease-out forte `cubic-bezier(.16,1,.3,1)`. Começa rápido, chega macio. Esvaziar é mais curto: 60–75% desse tempo.
3. **Onda da superfície**: amplitude ~2–3px no meio do enchimento, diminuindo até 0 conforme chega no topo. Onda grande vira desenho animado; o ponto é só sugerir líquido.
4. **Balanço ao assentar**: ao bater no topo, a superfície inclina ±2° no máximo, com spring leve (rigidez ~140, amortecimento ~12, massa 1), 1–2 oscilações e para. Se balançar a terceira vez, tá mole demais.
5. **Parar de verdade**: terminou de encher e assentar, cancela o `requestAnimationFrame`. Coração cheio fica parado, sem pulsar, sem brilhar, sem loop.
6. **Interromper**: tocar de novo no meio inverte do nível atual, sem pular pro começo nem pro fim. Estado (favorito sim/não) já valeu no toque; a animação só acompanha.
7. **Só transform/opacity** no grupo do líquido (`translateY` + `rotate` pequeno da superfície). Nunca animar `height` do SVG nem redesenhar path a cada frame se der pra transladar a onda pronta.
8. **Reduced-motion**: sem líquido, sem balanço — troca de estado com fade ≤150ms. Favorito continua óbvio pelo preenchimento e pelo rótulo/estado acessível (`aria-pressed`).
9. **Alvo e leitura**: botão mínimo 48px, coração centralizado no espaço dele sem colidir com título ou outros ícones (gate do Goenji). Cheio × vazio distinguível sem depender só de cor: contorno vazio vs. preenchido sólido.

## Checklist de prova

- [ ] Favoritar: enche em ~0,5s, onda visível mas contida, assenta com no máximo 2 balanços e para — sem pulsar depois.
- [ ] Desfavoritar: esvazia mais rápido que encheu, do nível atual se interromper no meio, sem salto.
- [ ] Tocar rápido várias vezes: estado final bate com o último toque, animação nunca trava nem fica no meio.
- [ ] Estado gravou de verdade: fechar e reabrir o app mantém o favorito (a animação não é a fonte da verdade).
- [ ] Nenhum outro lugar do app usa o enchimento além de favoritar e, no máximo, concluir treino.
- [ ] Reduced-motion: fade seco, estado claro, `aria-pressed` correto.
- [ ] Coração centralizado, sem colidir, alvo ≥48px, testado com uma mão no celular.
- [ ] Cor chapada, sem gradiente/glow; console limpo; nenhum loop de animação rodando parado.
