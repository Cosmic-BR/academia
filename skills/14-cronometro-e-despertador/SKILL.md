---
name: cronometro-e-despertador
description: Cronômetro do treino e despertador/timer de descanso do app de academia — marcar tempo de cada treino, série e descanso, com alarme/vibração no fim. Use em qualquer tela de treino, descanso ou histórico de tempo.
---

# Cronômetro e despertador do treino

O app tem que ter várias opções de tempo. Se não tiver, colocar:

- **Cronômetro do treino**: começa quando o treino começa, mostra o tempo total correndo, pausa/continua, e salva o tempo de cada treino no histórico.
- **Tempo por exercício/série**: quanto tempo levou em cada um, registrado sem a pessoa precisar anotar.
- **Despertador de descanso**: a pessoa marca o tempo de descanso (ex.: 30s, 60s, 90s ou livre), conta regressivo, e no fim avisa com vibração + som (se o som estiver ligado). Funciona com a tela apagada/bloqueada na medida do possível (notificação/vibração), porque na academia o celular fica no bolso.
- **Despertador livre**: marcar qualquer tempo (ex.: 5 min de esteira, 1 min de prancha) e ser avisado no fim.
- Atalhos de tempo grandes e fáceis de tocar com uma mão, mão suada: botões 56–64px, sem digitar número se der pra tocar.

## Regras

- Timer não pode travar nem atrasar porque a tela animou ou o 3D carregou. Contar pelo relógio real (timestamp), não somando tick.
- Fechar e reabrir o app no meio do descanso: o tempo continua certo.
- Fim do descanso avisa uma vez, claro, sem ficar apitando sem parar. Botão grande de "próxima série" junto do aviso.
- Interface fluida igual ao resto: número do timer muda sem pular layout, sem animação enfeitando a contagem.

## Checklist de prova

- [ ] Cronômetro do treino salva tempo total no histórico
- [ ] Descanso marcado avisa com vibração/som no tempo certo, tela bloqueada incluída no teste
- [ ] Fechar/reabrir no meio mantém o tempo certo
- [ ] Despertador livre funciona
- [ ] Tudo tocável com uma mão, sem digitar
