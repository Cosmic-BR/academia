---
name: uso-real-na-academia
description: Regras de uso real do app de academia dentro da academia — uma mão, botão 56–64px, 1 toque por série, timer que vibra, offline-first e testes no celular real. Use em qualquer tela de treino, timer, salvamento ou decisão de fluxo do app.
---

# Uso real na academia

Na academia ninguém navega com calma: é **uma mão só** (a outra segura peso, garrafa ou toalha), dedo suado, pressa entre séries, brilho alto na tela, Wi-Fi da academia ruim e interrupção constante. Toda decisão de fluxo passa por esse teste: funciona assim, ou não presta.

## Uma mão e poucos toques

- Abrir o app → cair no treino de hoje em **no máximo 2 toques** até começar. Sem cadastro, tutorial longo ou várias telas antes de treinar. Sem login no MVP.
- **Botão principal 56–64px de altura**, sempre na zona do polegar (parte de baixo da tela). Alvo mínimo de qualquer toque: 48px. Nada de ícone pequeno no canto superior como ação principal.
- **Registrar uma série = 1 toque** no check grande, com peso e repetições já pré-preenchidos da última vez.
- Ajustar kg/reps por botões **+/− grandes (mín. 48px)**. Teclado numérico nunca é o caminho principal.
- Editar séries durante o treino sem sair da tela. Substituir exercício mantendo séries e descanso. Pular exercício e voltar depois.
- **Desfazer visível** por alguns segundos (excluir série, encerrar treino) em vez de caixinha de confirmação travando o fluxo. Modal só pra descartar treino.
- Sem modal no meio do treino. A tela de treino em andamento é a mais simples do app inteiro.
- Ícone sempre com rótulo de texto embaixo — ícone sozinho vira adivinhação com pressa. Hover nunca é o único caminho (não existe hover no celular).

## Timer de descanso que avisa de verdade

- Concluiu a série → descanso **começa sozinho**, na mesma tela, com anel + número gigante e botões grandes de +15s / pular.
- Fim do descanso: **vibração forte + som curto distinto**, mesmo com a tela bloqueada ou em outro app — a pessoa não fica olhando a tela.
- Timer calcula por **relógio real** (timestamp de fim), nunca contando ticks: trocar de aba, minimizar ou matar o app não zera nem trava o descanso. Reabrir volta na mesma série com o tempo certo.
- Som e vibração configuráveis (ligar/desligar), mas ligados por padrão.
- Tela acesa (WakeLock) **só** com treino ativo/descanso rodando; solta ao terminar. Tela ligada à toa come bateria.

## Leitura em 2 segundos, de longe

A pessoa lê com o celular apoiado no aparelho, a ~1m. Hierarquia brutal, nesta ordem e grande: **nome do exercício, série atual (2 de 4), peso × repetições, próximo exercício**. O resto é secundário e menor.

- Números grandes, fonte tabular (não pulam quando mudam), contraste alto. Nada de texto cinza claro pequeno.
- Estado nunca só por cor: feito/atual/falta levam ícone + texto junto ("Feito", "Agora").
- Fonte do sistema ampliada 130–150% sem quebrar layout nem cortar o botão principal.
- Modo escuro de verdade (bateria do AMOLED + brilho da academia) e opção de reduzir animações.
- Botões com nome acessível pra leitor de tela — custa pouco, evita botão "mudo".

## 3D sob demanda, não no caminho

- Na tela de treino: imagem estática leve + nome. O 3D abre com 1 toque quando a pessoa quer ver a execução, e pausa ao sair da tela.
- Nunca vários 3D animando ao mesmo tempo numa lista. Um player só, reaproveitado.
- Exercício baixa só quando abre e fica em cache; pré-carregar em segundo plano os próximos do treino do dia, sem travar a tela.
- Modo economizar dados: só imagem estática, 3D só se tocar.

## Offline-first (não "funciona sem internet também")

- Treino do dia, histórico recente e imagens dos exercícios do treino ficam salvos no aparelho (IndexedDB + cache do service worker). **Modo avião treina do início ao fim**, registra tudo e sincroniza depois numa fila — nunca travar a tela esperando servidor.
- Salvar automaticamente cada série concluída. Fechar/matar o app no meio e reabrir volta exatamente de onde parou.
- PWA instalável na tela inicial, tela cheia, sem barra do navegador roubando espaço. Abre no treino de hoje em menos de ~2s já instalado.
- Atualização do app **nunca no meio do treino** — aplica ao fechar/reabrir.
- Internet ruim: tela nunca fica em branco esperando; mostra o que já tem salvo e avisa discreto que está offline.
- Backup manual exportar/importar JSON desde o MVP (trocar de celular não pode apagar o histórico). Catálogo de exercícios separado dos dados do usuário: atualizar catálogo nunca apaga histórico, ID de exercício é permanente.
- Bateria: 3D com FPS limitado, renderização pausada fora da tela, nada de GPS/polling em segundo plano. Treino de 1h não pode ser o maior gasto de bateria do dia.

## Detalhes que app de verdade não esquece

- Carga/reps da última vez pré-preenchidas; mostrar a carga usada na última vez.
- Exercício unilateral: registrar lado esquerdo e direito. Exercício por tempo/distância, não só reps.
- Série de aquecimento separada das séries válidas. Campo de observação (dor, aparelho ocupado).
- Alternar kg/lb. Busca por apelido ("supino reto", "bench press") com e sem acento. Filtro "sem equipamento" e troca rápida quando o aparelho está ocupado.

## Checklist de prova (no celular real, não no PC)

Passar só no navegador do PC (mouse preciso, internet boa) não prova nada. Critério de aceite medido no Redmi do Goenji, em condição de academia:

- [ ] **Modo avião**: treino completo sem internet, sem erro, sem perder série; ao religar a rede, sincroniza sozinho
- [ ] **Matar e reabrir no meio do descanso**: volta na mesma série, timer correto (não zerado, não travado)
- [ ] **Tela bloqueada**: descanso termina com tela apagada → vibra e toca som mesmo assim
- [ ] **Uma mão e dedo suado**: registrar série, ajustar peso e pular descanso só com o polegar, sem mirar em botão pequeno (principal 56–64px conferido)
- [ ] **Velocidade**: app instalado abre no treino de hoje em <~2s; busca entre os 684 responde na hora sem travar a digitação
- [ ] **3D sem cozinhar o celular**: vários exercícios 3D seguidos por ~30min de treino simulado, sem esquentar a ponto de incomodar, sem travar, sem drenar bateria
- [ ] **Interrupções**: ligação/WhatsApp no meio, trocar de app e voltar, bateria em 15% — treino continua de onde parou
- [ ] **Leitura de longe**: celular apoiado a ~1m, brilho normal — lê exercício, série e peso sem pegar o aparelho
- [ ] **Fonte grande**: sistema em 150% — nada cortado, botão principal alcançável
- [ ] **Internet ruim de verdade**: Wi-Fi fraco simulado — tela nunca em branco, mostra o salvo e avisa offline discreto
- [ ] Screenshot real de cada tela + console sem erro antes de chamar de pronto
