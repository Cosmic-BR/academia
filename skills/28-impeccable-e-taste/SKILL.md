---
name: impeccable-e-taste
description: Vocabulário de design preciso + referência boa antes de desenhar, adaptado ao Kargal a partir dos princípios do Impeccable e da Taste Skill. Use ao pedir, revisar ou corrigir qualquer tela — nomear a operação certa em vez de "deixa mais bonito", e mirar numa referência real antes do primeiro pixel.
---

# Impeccable + Taste no Kargal: falar design e mirar antes de desenhar

Duas ideias que faltavam nas outras skills: **(1)** quem constrói precisa de vocabulário preciso pra pedir e corrigir design (Impeccable), e **(2)** gosto não nasce do nada — nasce de referência boa escolhida antes de desenhar (Taste Skill). Sem isso, o pedido vira "deixa bonito" e o resultado vira o genérico que a IA já ia fazer.

## 1. Vocabulário: um verbo por correção

Pedido vago gera redesign aleatório. Cada correção é **um verbo + um alvo** ("aplica *typeset* na tela de descanso"), nunca "melhora tudo":

| Verbo | O que faz | Exemplo no Kargal |
|---|---|---|
| `bolder` | amplifica design tímido: mais contraste, peso, tamanho | número da carga pequeno demais na série |
| `quieter` | abaixa design barulhento: menos cor, brilho, movimento | descanso chamando mais atenção que o treino |
| `distill` | remove o que a tela não precisa | card, selo e texto que não ajudam a marcar a série |
| `colorize` | traz cor pra interface cinza — cor com função, não enfeite | estado "série feita" sem cor própria |
| `typeset` | conserta fonte, hierarquia e tamanhos | título, carga e rep tudo do mesmo tamanho |
| `layout` | conserta espaçamento, alinhamento e ritmo | margens tortas, respiro desigual entre blocos |
| `animate` | adiciona transição/feedback com função (skill 11/23) | toque sem resposta visível |
| `delight` | personalidade pontual, um momento por tela no máximo | concluir treino sem nenhum sinal de conquista |
| `polish` | acabamento final: alinhamento fino, estados, detalhes | ícones desalinhados, texto cortando |
| `critique` | revisão com nota e ordem do que corrigir primeiro | antes de entregar qualquer tela |
| `audit` | checagem técnica: acessibilidade, performance, responsivo | contraste, alvo de toque, travamento |

Regra: **um verbo por vez, no alvo nomeado**. Mudou, printa, compara, só então o próximo verbo. Quem pede "deixa mais bonito" recebe de volta a pergunta: qual verbo, em qual tela?

## 2. Referência antes do desenho (taste)

Antes de desenhar tela nova ou redesenhar uma existente:

1. **Classifica a tela**: é tela de trabalho (marcar série, timer), de leitura (histórico, biblioteca) ou de entrada (login, início)? Cada tipo tem referência própria — tela de trabalho mira em app de treino bom e rápido, não em landing page premiada.
2. **Escolhe 2–3 referências reais** (app de academia bom, interface mobile premiada, site bem feito) e anota **o que exatamente** vai pegar de cada uma: hierarquia, espaçamento, jeito do número grande, ritmo da lista. Referência sem anotação vira cópia ou vira nada.
3. **Anota também a anti-referência**: o que essa tela nunca pode parecer (template genérico, dashboard de SaaS, app fitness roxo-azul). Anti-referência escrita evita o deslize silencioso pro padrão.
4. **Direção nomeada em uma frase** antes do pixel: ex. "grafite seco, número-herói, uma cor de ação, zero enfeite". Se a frase não decide nada, não é direção.
5. **Um sistema só**: uma paleta, uma escala de fonte, um raio, um jeito de botão (skills 21/26). Misturar dois sistemas na mesma tela é o tell mais rápido de IA.
6. **Texto simples e real**: rótulo diz o que acontece ("Marcar série", "Descanso 60s"), nada de frase de marketing dentro do app. Copy genérica entrega a IA tanto quanto gradiente.

## 3. Regras que tiram a cara genérica

- **Hierarquia por diferença, não por caixa**: tamanho, peso e espaço separam; card dentro de card é proibido. Se tudo tem fundo e borda, nada manda na tela.
- **Um herói por tela**: na série é a carga/rep; no descanso é o tempo; no exercício é o boneco 3D. O resto é apoio, menor e mais quieto.
- **Bordas alinhadas**: margem esquerda e direita iguais em todos os blocos da tela; desalinhamento de 4px já entrega descuido.
- **Cor com emprego**: cada cor tem função nomeada (ação, feito, descanso, erro). Cor sem função sai.
- **Fonte com escolha**: nada de fonte padrão por preguiça; escala fechada, número com largura fixa pra não dançar (skill 26).
- **Movimento quieto**: microinteração confirma o toque e some; efeito chamativo só num momento pensado por tela, nunca em tudo (skills 11/23).
- **Ícone próprio e centrado**, sem tile arredondado igual em cima de cada título (skills 15/16).
- **Estado vazio e erro desenhados**, não esquecidos: tela sem treino, sem internet, conta nova — cada um com texto direto e próximo passo.

## 4. Conferência no aparelho de verdade

Design não se aprova no código nem no print do PC: abre a tela no celular (largura real, luz da academia, uma mão), printa, e roda `critique` + `audit` nesse print (skill 24). Achado vira lista ordenada por gravidade — bloqueante primeiro, acabamento por último — e cada item volta como um verbo da tabela acima.

## Checklist de prova

- [ ] Cada pedido/correção foi um verbo + alvo nomeado, um por vez, com print antes/depois
- [ ] Tela nova teve 2–3 referências reais anotadas (o que pegar de cada) + anti-referência escrita
- [ ] Direção da tela cabe numa frase que decide de verdade
- [ ] Um sistema só na tela: paleta, fonte, raio e botão consistentes (21/26)
- [ ] Um herói por tela; hierarquia por tamanho/peso/espaço, sem card dentro de card
- [ ] Toda cor tem função nomeada; texto é direto, sem frase de marketing
- [ ] Estados vazio/erro/offline desenhados com próximo passo claro
- [ ] `critique` + `audit` rodados no print do celular real, achados ordenados e corrigidos por verbo

## Fontes

Princípios observados e adaptados com palavras próprias — nenhum texto ou código copiado. Originais baixados na máquina da Muse em `~/workspace/skills-originais/` (não rodar script deles sem auditoria).

- Impeccable (pbakaus) — vocabulário de design pro agente, comandos por verbo, critique/audit, detector de slop. Grátis, Apache-2.0: https://github.com/pbakaus/impeccable
- Taste Skill (Leonxlnx, tasteskill.dev) — direção de arte, imagem de referência e conferência no navegador em vez de página genérica. Grátis, MIT: https://github.com/Leonxlnx/taste-skill
