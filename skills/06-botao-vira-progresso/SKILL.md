---
name: botao-vira-progresso
description: Botão de ação que morph no lugar e vira barra de progresso enquanto a tarefa roda, depois volta a ser botão (sucesso ou erro). Use em baixar exercício/treino, salvar, exportar/importar e sincronizar no app de academia.
---

# Botão vira progresso

## O que é

O botão que disparou a tarefa **é** o lugar onde o progresso aparece: ele encolhe/morph no próprio espaço, vira uma barra que enche conforme o trabalho avança e, ao terminar, volta a ser botão — mostrando o resultado no caminho (check de sucesso ou erro com tentar de novo). Sem modal, sem toast pra ação simples, sem spinner solto: o olho já está no botão, a resposta aparece ali.

## Onde usar no app de academia

- **Baixar exercício 3D / pacote do treino do dia**: botão "Baixar" vira barra com % enquanto baixa sob demanda; termina, vira "Baixado ✓" e depois volta ao estado normal (ou some, se não faz mais sentido).
- **Salvar treino / finalizar treino**: "Finalizar" vira progresso curto enquanto grava no IndexedDB, depois check e navega. Se a gravação for instantânea (<150ms), nem morph: sucesso direto.
- **Exportar/importar backup (JSON)**: botão vira barra durante leitura/escrita do arquivo.
- **Sincronização futura**: "Sincronizar agora" vira barra; progresso real da fila, não fingido.
- **Atualizar catálogo de exercícios**: idem, com % real de itens processados.

## Onde NÃO usar

- Ação instantânea e frequente (concluir série, +/− kg/reps): check morph rápido no lugar, sem barra. Barra ali é teatro.
- Timer de descanso: ele já tem o próprio anel/número gigante. Não enfiar progresso de descanso dentro de botão.
- Progresso que não dá pra medir: se não sabe a %, não inventa número subindo. Ou usa barra indeterminada honesta (vai e volta) por no máximo ~3s, ou repensa a tarefa. % falso que trava em 90% destrói confiança.
- Tarefa longa que a pessoa pode deixar rodando e sair da tela (baixar pacote grande): aí é progresso em segundo plano com aviso, não botão preso.
- Nunca travar o resto da tela por causa de um botão: só ele fica desabilitado, o treino continua usável.

## Como fazer

**Morph sem salto de layout**
- O botão mantém a mesma caixa (largura/altura do layout não muda pra vizinhança). Por dentro: o rótulo sai com fade, a barra entra no mesmo espaço. Se o botão encolher visualmente, encolhe com `transform: scaleX` a partir do centro — o espaço reservado continua o mesmo, nada ao redor se mexe.
- Só `transform` e `opacity`. Proibido animar width/height/top/left e `transition: all`. A barra enche com `scaleX` (transform-origin na esquerda), nunca com width.

**Timing**
- Toque: feedback no pointerdown, scale 0,97 em 90–120ms (regra da casa).
- Morph botão → barra: 220–280ms, ease-out forte `cubic-bezier(.16,1,.3,1)`. Rótulo fade out nos primeiros 40%, barra fade in junto.
- Barra enchendo: segue o progresso real, suavizado com transição de 150–200ms linear no scaleX pra não dar tranco entre atualizações. Nunca volta pra trás.
- % em número tabular ao lado/dentro, atualiza seco (sem animar dígito).
- Sucesso: barra completa → check desenhando (stroke) + "Pronto" por 800–1200ms → morph de volta pro botão em 200–250ms (saída um pouco mais rápida que a entrada). Se a ação muda de tela (finalizar treino), o check aparece e navega — não volta pra botão à toa.
- Botão desabilitado durante o progresso, sem aceitar toque repetido (nada de disparar duas vezes).

**Erro volta ao estado anterior**
- Falhou: barra para, morph de volta pro botão original com rótulo de erro curto ("Falhou — tocar pra tentar de novo") e cor de erro só no texto/borda. Nada do que a pessoa preencheu se perde.
- Cancelar (se houver): volta ao botão original no mesmo morph, sem modal de confirmação pra cancelar download/salvamento simples.

**Reduced-motion**
- Sem morph elástico: troca seca ou fade ≤150ms entre botão, barra e resultado. A barra ainda enche (é informação, não enfeite), sem suavização extra.

**Acessibilidade**
- Botão com `aria-busy="true"` durante o progresso e `role="progressbar"` com `aria-valuenow` real na barra. Resultado anunciado via `aria-live="polite"` ("Download concluído" / "Falhou, tente de novo").
- Alvo de toque continua 56–64px de altura nos botões principais, também durante o morph.

## Checklist de prova

- [ ] Vídeo/screenshot real: botão morph no lugar, vizinhança não se mexe (zero salto de layout).
- [ ] % é progresso real medido, nunca inventado nem travando em 90%.
- [ ] Toque repetido durante o progresso não dispara a tarefa duas vezes.
- [ ] Sucesso mostra check e volta a ser botão (ou navega, se for finalizar treino).
- [ ] Erro simulado (modo avião no download): volta ao botão com "tentar de novo", sem perder dados preenchidos.
- [ ] Ação instantânea (<150ms) não mostra barra piscando.
- [ ] Só transform/opacity no código; reduced-motion troca sem morph; testado no celular (Redmi).
