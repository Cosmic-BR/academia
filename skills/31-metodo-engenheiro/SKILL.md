---
name: metodo-engenheiro
description: Método de trabalho no Kargal — interrogar o plano antes de programar, teste que falha antes da implementação e revisão do próprio código em dois eixos (padrões do projeto e pedido original). Use em toda tarefa de código maior que um ajuste pontual.
---

# Método engenheiro (Kargal)

Três disciplinas, nesta ordem. Pular uma é como a tarefa volta quebrada.

## 1. Interrogar o plano antes de programar

Antes da primeira linha, responda por escrito (curto) — se não sabe responder, pergunte ao Goenji, uma pergunta de cada vez, em vez de chutar:

- O que exatamente muda pro usuário na tela? (uma frase, sem jargão)
- O que **não** pode quebrar? (ex.: registro de série offline, timer com tela bloqueada, dados de perfil)
- Qual o caminho mais simples que resolve? O que está sendo inventado além do pedido?
- Onde isso encosta: dados salvos, conta/perfil, canvas 3D, timer? Encostou em dado salvo = plano de migração antes, não depois.
- Como vou provar que funcionou? (teste, print, uso real no celular — nomear agora)

Decisão difícil de desfazer (formato de dado, nome de tela/rota, estrutura de perfil) fica registrada em uma linha no projeto, com o porquê. Termo novo do domínio (série, descanso, perfil, treino) usa sempre a mesma palavra em código, tela e conversa.

## 2. Teste antes da implementação

- Para lógica (cálculo de volume, timer, sincronização, troca de perfil, salvar/restaurar): escreva primeiro o teste que descreve o comportamento certo, rode e veja **falhar pelo motivo certo**. Só então implemente o mínimo pra passar. Depois limpe sem mudar comportamento.
- Um comportamento por vez, fatia vertical fina: um caminho completo funcionando vale mais que cinco metades.
- Bug: primeiro reproduza com teste/caso mínimo que falha, depois corrija, e o teste fica pra sempre como trava de regressão.
- Interface visual não se prova com teste unitário: prova é print da tela real + checklist da skill da tela (11, 12, 24, 25). Não invente teste falso pra fingir cobertura.
- Teste que nunca falhou não prova nada. Se passou de primeira, desconfie do teste.

## 3. Revisar o próprio código em dois eixos

Antes de dizer "pronto", revise o diff inteiro como se fosse de outro, em duas passadas separadas (não misture — uma contamina a outra):

**Eixo A — Padrões do projeto**
- Segue as skills do repo (11 fluidez, 12 uso real, 15/24 anti-slop, 16 ícone/toque, 17 performance, 21 tokens, 26 tipografia/cor)?
- Valor solto inventado na tela (cor, espaço, tempo de animação fora dos tokens)? Nome confuso? Código morto, duplicado ou mais complexo que o problema?
- Um canvas 3D só, nada pesado no caminho do toque, offline continua funcionando?

**Eixo B — Pedido original**
- Relendo o pedido palavra por palavra: cada item foi entregue? Algo foi entregue a mais sem pedir? Algo foi trocado por uma versão "parecida"?
- O comportamento bate com o que foi combinado (ex.: despertador vibra com tela bloqueada, trocar de perfil não mistura treino)?

Achou problema em qualquer eixo: corrige e revisa de novo só o trecho mexido. Revisão sem achado nenhum em diff grande é revisão que não olhou.

## Checklist de prova

- [ ] Plano interrogado por escrito antes de codar; dúvida real virou pergunta, não chute
- [ ] Lógica nova/corrigida tem teste que falhou antes e passa agora
- [ ] Fatia fina e completa, sem inventar além do pedido
- [ ] Diff revisado nos dois eixos, achados corrigidos
- [ ] Tela mexida: print real + checklist da skill correspondente
- [ ] Nada que já funcionava quebrou (offline, timer, perfil, dados salvos)

## Fontes

- Vídeo TikTok do Goenji (2027-01-01) citando as skills do Matt Pocock em 1º lugar: questionar o plano, testes antes, revisar o próprio código.
- Repo original: https://github.com/mattpocock/skills — "Skills For Real Engineers", MIT, grátis. Original baixado em `~/workspace/skills-originais/matt-pocock-skills/` (skills `grill-me`/`grill-with-docs`, `tdd`, `code-review`). Esta skill é versão própria adaptada ao Kargal, não cópia do texto original.
