---
name: unslop-9-passos
description: Tirar cara de IA de uma tela do Kargal em 9 passos, na ordem — auditar os sinais, propor direção visual e esperar aprovação, só depois refazer espaçamento, cor, ícones, texto, tipografia, layout, detalhes, imagens e movimento. Use quando uma tela pronta estiver genérica/feia de IA, depois das skills 15 e 24.
---

# Unslop em 9 passos (Kargal, celular)

Tela que funciona mas parece feita por IA não se conserta trocando uma cor. Se conserta como designer revisando: primeiro caça o que entrega, depois decide a cara, depois refaz em ordem fixa — um passo por vez, sem pular, porque cada passo segura o próximo. Adaptado pro Kargal: app de academia no celular, uma mão, dentro da academia, identidade própria (nada de Cosmic, nada de roxo genérico).

## 1. Auditoria — caça os sinais antes de mexer

Olha a tela real (screenshot no celular, largura de verdade) e lista cada sinal de IA **com onde ele está** (posição na tela / arquivo). Sinal sem endereço não entra na lista.

Sinais pra caçar:

- Gradiente roxo-azul (fundo, botão ou texto), brilho/glow em volta de card ou botão
- Emoji fazendo papel de ícone ou de rótulo
- Espaçamento torto: respiros diferentes pra mesma relação, tudo apertado ou tudo flutuando
- Layout genérico: cards iguais em fila, tudo centralizado, mesma sombra/raio em tudo
- Texto gritado ou vago ("eleve seu treino", "sua jornada fitness") que não diz o que a tela faz
- Fonte padrão em tudo, número de carga/rep do mesmo tamanho do resto
- Ícone de biblioteca misturado (traços diferentes), ícone fora do centro do seu espaço
- Animação de enfeite igual em tudo, ou tela morta sem resposta ao toque

Anota também **o que está certo e não pode quebrar**: função, botão, dado, fluxo. Refazer visual nunca apaga função.

## 2. Direção — propõe e espera aprovação (não mexe antes)

Antes de tocar em qualquer pixel, escreve a direção em poucas linhas, tirada do produto — não de template:

- **Caráter**: 2–3 palavras da cara da tela (ex.: "ferro, quadro de academia, número grande")
- **Mundo**: de onde vem o visual (anilha, quadro de giz, cronômetro de boxe — escolher um e justificar)
- **Momentos de cor**: os 1–2 lugares onde a cor de ação aparece; o resto é neutro
- **Detalhe-assinatura**: um elemento só do Kargal que se repete (ex.: número-herói de kg, barra de série como anilha)
- **Prévia**: mockup/imagem da tela na direção proposta, antes de aplicar

**Para aqui e espera aprovação.** Direção reprovada = volta pro passo 2, não "ajusta no caminho". Aprovou, a direção vira lei pros 9 passos: nenhum passo inventa cor/fonte/raio fora dela.

## 3. Os 9 passos, nesta ordem

Um passo por vez, conferindo a tela depois de cada um. Não mistura passos: cor não se decide enquanto espaçamento está torto.

1. **Espaçamento** — grade fechada (múltiplos de 4/8px), mesmo respiro pra mesma relação, margem lateral única, alvo de toque ≥48px (principal 56–64px). Alinhar bordas antes de enfeitar.
2. **Cor** — paleta nomeada e curta da direção: fundo, superfície, texto, cor de ação sólida. Gradiente e glow saem; ênfase vem de peso/tamanho, não de brilho. Contraste medido (texto ≥4,5:1).
3. **Ícones** — um conjunto só, mesmo traço, ícone próprio centrado no seu espaço, sem colidir com texto/vizinho. Emoji fora.
4. **Texto** — cada rótulo diz o que faz, direto, em português de academia ("Registrar série", "Descanso 90s"). Sem slogan, sem urgência falsa, sem número inventado.
5. **Tipografia** — escala fechada, fonte de título com cara própria, número de carga/rep/timer como herói (maior da tela, algarismo alinhado que não pula ao mudar).
6. **Layout** — hierarquia de verdade: um elemento manda na tela, resto menor e em ordem de uso com uma mão (ação principal embaixo, no alcance do polegar). Card só onde agrupa de verdade.
7. **Detalhes** — raio por papel (1–2 valores), borda/divisor só onde separa, sombra só marca elevação real, estado vazio/erro com a cara do Kargal. Detalhe-assinatura entra aqui.
8. **Imagens** — imagem principal (hero) só se a tela pedir de verdade. Se pedir: mostra o prompt antes, espera aprovação, gera, e confere se combina com a direção — imagem genérica de banco/IA brilhante reprova. No Kargal, o boneco 3D do exercício costuma ser a imagem; não trocar por foto de enfeite.
9. **Movimento** — por último, e só o que responde ao toque (skills 01–10, timings da 11, gestos da 23). Animação que não informa nada sai. Fluidez no celular comum vale mais que efeito bonito.

## Regras que não quebram

- Nada muda antes da direção aprovada (passo 2 é portão, não sugestão)
- Um passo por vez, na ordem; pular passo = voltar
- Trocar slop por outro slop (creme-terracota, preto-verde-ácido sem motivo) reprova — motivo escrito ou sai
- Função, dado e fluxo intactos do começo ao fim; conferiu no celular real, não só no código
- Imagem gerada só com prompt mostrado + aprovação prévia

## Checklist de prova

- [ ] Auditoria listou cada sinal com endereço (tela/arquivo), e o que não pode quebrar
- [ ] Direção escrita (caráter, mundo, cor, assinatura) + prévia aprovada antes de mexer
- [ ] 9 passos feitos na ordem, um por vez, conferindo a tela entre eles
- [ ] Nenhum gradiente roxo-azul, glow, emoji-ícone ou texto vago sobrou
- [ ] Ícones de um conjunto só, centrados, sem colisão; alvo de toque grande
- [ ] Número de carga/rep/timer manda na tela e não pula ao mudar
- [ ] Imagem principal: ou não tem, ou teve prompt mostrado e aprovado
- [ ] Movimento só responde ao toque; tela fluida no celular real
- [ ] Screenshot final da mesma tela comparado com o inicial; função intacta

## Fontes

- Skill original **unslop**, de Damir Sokolovsky (@heydamir): https://github.com/heydamir/unslop — gratuita, licença **CC BY 4.0** (usar/adaptar/compartilhar, inclusive comercial, creditando o autor e linkando o repositório). Original baixada em `~/workspace/skills-originais/unslop/`. Esta skill é versão aprendida, escrita com palavras próprias e adaptada ao Kargal, com crédito mantido conforme a licença.
