---
name: interface-de-app-com-ia
description: Como app feito com IA fica bonito em vez de slop — direção decidida antes do código, hierarquia por diferença, tokens fechados. Use em toda tela do Kargal feita ou revisada por IA.
---

# Interface de app com IA — bonito, não slop

App com IA fica com cara de IA quando ninguém decide nada: a IA preenche cada decisão com a média da internet (gradiente roxo, Inter, tudo centralizado, 3 cards iguais). Bonito é o contrário: decisão específica tomada antes, e a IA executando ela.

## Antes de codar (decidir, não pedir pra IA inventar)

1. **Brief de 5 linhas**: pra quem é, o que a pessoa sente nos primeiros 5 segundos, 3 adjetivos, 1 referência real, e o que nunca pode parecer.
2. **3 direções diferentes** pra escolher uma: nome, referência do mundo real, fonte display + fonte de texto, 4 cores com hex, raio de canto, traço de layout. Escolhida uma, as outras morrem.
3. **Travar em tokens** (variáveis CSS) antes do primeiro componente: 4 cores só (fundo, texto, secundária, destaque), escala de fonte, escala de espaçamento, 2 raios no máximo. Valor solto fora da escala (13px aqui, 22px ali) é sinal de slop.

## Hierarquia é diferença

Tela gerada falha porque tudo tem o mesmo peso: mesmo tamanho, mesmo espaço, mesmo canto, olho sem pra onde ir. Design é criar diferença de propósito:

- **Uma coisa manda por tela.** No Kargal: o número (carga/rep/tempo) ou o boneco 3D. O resto é pequeno de verdade.
- **Espaço é a ferramenta mais forte**: título com 48px acima e 12px abaixo pertence ao bloco de baixo. Espaço igual dos dois lados = elemento flutuando.
- **Tamanho com salto real**: título pelo menos 2,5x o texto. Dois tamanhos com diferença grande vencem cinco tamanhos parecidos.
- **Peso antes de cor**: 400 → 600 cria ênfase sem bagunçar. Cor é a ferramenta mais fraca e mais abusada: destaque só funciona se quase nada mais tiver cor.
- Se tudo tá enfatizado, nada tá. Baixar o contraste do resto funciona melhor que subir o do principal.

## Tipografia e espaçamento (números)

- Fonte display com caráter nos títulos, fonte de trabalho no corpo. Inter/Roboto/Arial no título = default intocado.
- Só 4 tamanhos: rótulo 12, corpo 16–17, título secundário 28, número/título principal ~52.
- Espaçamento em grade de 4px, layout em múltiplos de 8: 4/8/12/16/24/32/48/64. Dentro do componente passos pequenos, entre seções passos grandes.
- Densidade varia de propósito: tela de treino respira, lista de 684 é apertada. Um padding só pra tudo = gerado.
- Alinhado à esquerda, assimétrico. Centralizado é exceção decidida, não padrão. Texto de corpo nunca centralizado.

## Cor

- Uma cor dominante, um destaque afiado, resto neutro. Destaque só em ação principal, seleção e no número que importa.
- Cinzas de uma rampa neutra só, 3 papéis de texto: principal, secundário, apagado. Contraste mínimo 4,5:1 no texto.
- Gradiente/glow/sombra colorida só com motivo nomeado, no máximo um por tela. Profundidade vem de degrau de superfície e borda fina, não de brilho.
- Preto puro e branco puro em tudo também é default: fundo com temperatura (quente ou fria) combinando com o destaque.

## Evitar (assinatura de slop)

- Gradiente roxo-azul, texto em gradiente, blob desfocado, orbe brilhante, glass decorativo.
- Tudo em card igual com mesma borda cinza e sombra mole; card dentro de card. Agrupa com espaço e linha fina; card só pro que flutua de verdade.
- Emoji como ícone: um conjunto de ícones só, mesmo tamanho e mesmo traço (skill 16).
- Texto hype: "eleve", "desbloqueie", "jornada", "sem esforço". Rótulo direto, caixa normal, placeholder curto ("Buscar", não "Buscar qualquer coisa...").
- Número cada um num formato: kg, rep e tempo sempre no mesmo padrão.
- Banir palavra não salva: a IA só troca pro próximo default. O que salva é direção com ponto de vista + teste final: "outra IA faria essa mesma tela?" Se sim, refez.

## Checklist de prova

- [ ] Brief + direção escolhida escritos antes do código
- [ ] Tokens fechados: 4 cores, 4 tamanhos de fonte, grade de 4/8px, ≤2 raios
- [ ] Uma coisa manda por tela, resto visivelmente menor
- [ ] Nenhum item da lista de slop no screenshot real
- [ ] Teste: sem logo, não parece app genérico; outra IA não faria igual

## Fontes

- https://betadan.kr/en/guide/15
- https://uknowux.com/community/posts/beyond-the-purple-gradient-10-ways-to-make-ai-built-design-look-9
- https://pranavinnovates.com/design/
- https://standoutmcp.io/guides/make-vibe-coded-app-look-professional
- https://skillmd.com/skills/yogvidwankhede/design-judgment
- https://prjvvl.github.io/blog/design-bible-for-ai-agents/
