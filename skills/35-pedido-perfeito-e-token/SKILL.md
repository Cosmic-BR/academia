---
name: pedido-perfeito-e-token
description: Antes de construir tela/feature do Kargal, entrevistar até o pedido ficar fechado (grill-me), responder curto sem perder precisão (caveman) e achar a skill certa pra tarefa antes de inventar (find-skills). Usar em pedido vago, feature nova, ou quando token/tempo importa.
---

# Pedido perfeito, resposta curta, skill certa

Três métodos aprendidos de skills públicas gratuitas, adaptados ao Kargal. Não substitui as skills 11 (fluidez) e 12 (uso real): pedido fechado primeiro, depois elas mandam na tela.

## 1. Entrevistar até fechar (grill-me)

Pedido vago ("deixa mais bonito", "bota um treino novo") não vira código direto. Vira entrevista curta:

- Tratar o pedido como árvore de decisões: cada escolha abre outras (ex.: "treino de perna" → quais exercícios? ordem? descanso padrão? entra no perfil ou é avulso?).
- **Uma pergunta por vez**, sempre com a resposta recomendada junto, pra pessoa só confirmar ou corrigir. Nunca despejar 10 perguntas de uma vez.
- Pergunta que o código/projeto já responde, não perguntar: olhar o projeto primeiro.
- Parar quando não sobra suposição escondida: o que entra, o que fica fora, o que acontece no erro, como sabe que ficou pronto.
- Fechar com resumo de 3–5 linhas do que foi decidido e só construir depois do "isso aí".
- Feature pequena e clara não precisa de entrevista: se o pedido já fecha sozinho, construir direto. Entrevista é pra tirar dúvida real, não pra enrolar.

## 2. Responder curto (caveman)

Economizar token na conversa sem perder precisão técnica:

- Resposta primeiro, uma ideia por frase, sem saudação longa, sem recapitular o que a pessoa acabou de dizer.
- Cortar enchimento ("claro!", "ótima pergunta", "espero ter ajudado"), não cortar fato.
- **Nunca comprimir**: código, comando, caminho de arquivo, mensagem de erro, número (carga, rep, tempo, preço). Isso vai exato, byte a byte.
- Aviso de segurança, confirmação de apagar dado e decisão que a pessoa precisa tomar: frase completa e clara, sem abreviar. Economia não vale confusão.
- Ler menos também: log/diff/JSON gigante entra resumido (só as linhas do problema), original guardado pra consultar se precisar.
- Se a resposta já é curta por natureza, não forçar modo econômico: o ritual pode custar mais token do que economiza.

## 3. Achar a skill certa (find-skills)

Antes de inventar método pra uma tarefa nova, procurar se já existe skill boa:

- Primeiro olhar as skills desta pasta (01–34): tarefa de interface, animação, treino, conta e tempo já têm skill aqui. Achou, usar a daqui.
- Não achou: procurar no ecossistema público (skills.sh / GitHub) pela tarefa, não pelo nome bonito.
- Conferir antes de recomendar: quem fez, quantas instalações/estrelas, licença e preço (grátis primeiro; paga só avisar, nunca instalar sem ordem), e ler o SKILL.md de verdade — resultado de busca é propaganda, não prova.
- Desconfiar de skill com pouca instalação (<100) ou autor desconhecido; preferir fonte conhecida e uso comprovado.
- Skill boa e grátis: baixar/usar a original; pro repositório do Kargal vai a versão aprendida, nas próprias palavras, com link e crédito da original.
- Nunca instalar skill de terceiro sem a pessoa aprovar o que é e onde entra. Skill roda com a permissão do agente: ler antes de confiar.

## Checklist de prova

- [ ] Pedido vago foi entrevistado uma pergunta por vez, com recomendação, antes de codar
- [ ] Resumo do decidido foi confirmado antes de construir
- [ ] Respostas curtas, sem enchimento, e código/comando/número exatos
- [ ] Aviso importante saiu em frase completa, sem compressão
- [ ] Tarefa nova: skill desta pasta procurada antes de inventar método
- [ ] Skill externa conferida (autor, uso, licença, preço) e lida antes de recomendar
- [ ] Nenhuma skill paga instalada; nenhuma de terceiro sem aprovação

## Fontes

- grill-me / grilling — Matt Pocock, `mattpocock/skills`, MIT, grátis: https://github.com/mattpocock/skills
- caveman — Julius Brussee, `JuliusBrussee/caveman`, Apache-2.0 (skill também MIT), grátis: https://github.com/JuliusBrussee/caveman
- find-skills — Vercel Labs, `vercel-labs/skills`, MIT, grátis: https://github.com/vercel-labs/skills
- Originais baixadas em `~/workspace/skills-originais/` (grill-me, caveman, find-skills). Esta skill é versão aprendida, escrita nas próprias palavras pro Kargal.
