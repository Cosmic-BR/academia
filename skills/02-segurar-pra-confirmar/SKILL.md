---
name: segurar-pra-confirmar
description: Botão destrutivo que só confirma segurando pressionado até encher; soltou antes, volta tudo e nada acontece. Usar pra apagar/descartar no app de academia sem modal e sem apagar sem querer.
---

# Segurar pra confirmar

## O que é
Pra ação destrutiva, em vez de modal de "tem certeza?", a pessoa segura o botão pressionado e um preenchimento avança; completou, executa. Soltou antes do fim, o preenchimento volta e nada foi apagado. Toque sem querer não destrói nada.

## Onde usar no app de academia
- Excluir treino salvo, excluir exercício do treino, apagar histórico.
- Descartar treino em andamento (o único "descartar" do modo foco — sem modal no meio do treino).
- Apagar dados/exportação antiga, limpar cache de modelos 3D baixados.
- Qualquer ação sem volta ou chata de refazer, feita com uma mão e dedo suado: segurar é o freio.

## Onde NÃO usar
- Ação frequente e reversível (concluir série, +/− kg/reps, pular descanso): tem que ser 1 toque instantâneo, segurar aqui só irrita e atrasa o treino.
- Ação com desfazer fácil já visível: se tem "Desfazer" por alguns segundos, não precisa segurar também — um freio só.
- Confirmar coisa boa (salvar, começar, finalizar treino): segurar passa sensação de perigo, reservar pro destrutivo.
- Como único caminho sem alternativa acessível: quem não consegue segurar (teclado, leitor de tela, tremor) precisa de equivalente (ver Como fazer).

## Como fazer
- Segurar por 900–1200ms pra confirmar (destrutivo pesado, ex. apagar histórico: 1200ms; excluir um exercício: 900ms). Menos que isso confirma sem querer; mais vira castigo.
- Preenchimento só com `transform: scaleX` (origem na esquerda) ou anel com `transform`, nunca animar `width`. Avanço linear aqui é certo — é barra de progresso, tem que casar com o tempo real segurado. Cor de perigo (vermelho) só neste momento.
- Feedback no `pointerdown`: botão afunda scale 0,97 em 90–120ms e o preenchimento já começa. Texto muda pra instruir: "Segure pra excluir" → durante, "Segurando… solte pra cancelar".
- Soltou, deslizou o dedo pra fora ou o sistema interrompeu (ligação, trocar de app): cancela na hora, preenchimento volta em 180–250ms com ease-out forte `cubic-bezier(.16,1,.3,1)`, nada executa. Interruptível sempre, sem estado preso.
- Completou: executa uma vez só (travar contra disparo duplo), morph no lugar confirmando ("Excluído") + "Desfazer" visível por ~5s quando der pra desfazer. Vibração curta no completar, se vibração estiver ligada.
- Não sequestrar o scroll: segurar é no botão; arrastar pra rolar a lista cancela o segurar, nunca trava a rolagem da página.
- Acessibilidade: teclado segura Enter/Espaço pelo mesmo tempo OU confirma em duas etapas focáveis (primeiro toque arma "Confirmar exclusão?", segundo executa); leitor de tela anuncia a instrução e o resultado. Alvo de toque ≥48px, primário destrutivo longe do botão principal do polegar pra não colidir.
- Reduced-motion: sem afundar nem morph; preenchimento vira troca de texto/contagem simples ("segure… 1s") ou confirmação em duas etapas. A proteção contra toque sem querer continua igual.

## Checklist de prova
- [ ] Toque rápido e solta: nada apaga, preenchimento volta inteiro.
- [ ] Segura até o fim: executa uma vez só, com confirmação visível no lugar.
- [ ] Solta em 50%, arrasta o dedo pra fora, recebe interrupção: cancela nos três casos.
- [ ] Rolar a lista começando o arrasto em cima do botão: rola normal, não confirma.
- [ ] Tempo de segurar entre 900–1200ms medido, nem instantâneo nem eterno.
- [ ] Teclado/leitor de tela consegue excluir sem segurar com o dedo, e entende a instrução.
- [ ] Reduced-motion: proteção continua, sem animação de encher/afundar.
- [ ] Testado com uma mão no celular, dedo "suado" (toque impreciso): não apaga sem querer.
