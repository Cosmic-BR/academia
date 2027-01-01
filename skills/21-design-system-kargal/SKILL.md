---
name: design-system-kargal
description: Sistema de design do Kargal — tokens nomeados de cor, espaço, fonte e raio, componentes base e consistência entre telas. Use antes de criar qualquer tela/componente novo e ao revisar se a interface continua uma coisa só.
---

# Design system do Kargal

Interface bonita e fluida não é sorte por tela: é decisão tomada uma vez, nomeada, e reusada. Sem sistema, cada tela nasce com cor, espaço e raio diferentes e o app vira colcha de retalhos com cara de IA.

## Regra central: conjunto fechado de tokens

- Todo valor visual é token nomeado. Componente **nunca** usa hex, px ou fonte soltos no código.
- Se o valor que tu precisa não existe como token, ou tu usa o token mais próximo, ou cria token novo no arquivo de tokens com nome e motivo. Inventar valor plausível na tela é proibido.
- Um arquivo só é a fonte da verdade dos tokens (ex.: `tokens.css` com custom properties). Mudou o token lá, muda o app inteiro. Decisão de design fica escrita nesse arquivo/spec, não na memória da sessão.

## Tokens em 3 camadas

1. **Primitivo** — valor cru: `--ferro-900`, `--aco-100`, `--espaco-4`. Não diz onde usa.
2. **Semântico** — papel: `--cor-fundo`, `--cor-superficie`, `--cor-texto`, `--cor-texto-fraco`, `--cor-acao` (botão principal), `--cor-sucesso`, `--cor-perigo`, `--cor-borda`. Aponta pro primitivo.
3. **Componente** — uso fechado: `--botao-acao-fundo`, `--card-raio`, `--timer-fonte`. Aponta pro semântico, nunca direto pro primitivo.

Tema escuro/claro troca só a camada semântica. Componente não sabe que tema existe.

## Escalas fechadas (valores do Kargal)

- **Espaço** em grade de 4: 4, 8, 12, 16, 24, 32, 48. Margem lateral da tela: 16. Respiro entre seções: 24–32. Nada de 13px, 19px soltos.
- **Raio**: só três — `--raio-pequeno: 8px` (chip, campo), `--raio-medio: 14px` (card, botão), `--raio-grande: 20px` (folha/modal). Pílula é 999px, só onde a skill da animação manda.
- **Fonte**: duas famílias no máximo — uma de título/número (carga, rep e timer mandam na tela, peso forte, algarismo tabular pra número não dançar) e uma de texto. Escala: 13, 15, 17, 20, 28, 40. Abaixo de 13 não existe. Título nunca é só o texto maior: peso e espaço fazem a hierarquia.
- **Cor**: paleta curta e nomeada, identidade própria do Kargal (nada de Cosmic, nada de gradiente roxo-azul, glow ou glass — skill 15). Uma cor de ação só; sucesso/perigo só pra significado, nunca enfeite. Todo par texto/fundo passa contraste legível no celular sob luz de academia (validar, não chutar).
- **Sombra**: no máximo dois níveis, neutra e curta. Profundidade vem de superfície e borda, não de sombra mole colorida.
- **Movimento**: duração e easing também são token e vêm das skills 01–11. Animação fora do token é slop.

## Componentes base (criar uma vez, reusar sempre)

Botão de ação, botão secundário, botão destrutivo (segurar pra confirmar, skill 02), campo de texto, chip de filtro, card de exercício, linha de série, aba segmentada (skill 04), barra inferior, folha/modal, estado vazio, skeleton (skill 05). Cada um com estados desenhados: normal, pressionado, desabilitado, carregando, erro. Tela nova monta com esses blocos; componente novo só se nenhum base resolve, e aí ele entra no sistema com nome, não fica solto na tela.

Antes de criar componente: varredura de reuso — procura no projeto se já existe algo igual ou quase. Duplicar botão com outro nome é o começo da bagunça.

## Consistência entre telas

- Mesma margem, mesmo raio, mesma fonte de número em todas as telas: treino, biblioteca, login, perfil, histórico.
- Ícone próprio, mesmo traço/peso em todo o app, centrado sem colisão (skill 16). Alvo de toque ≥48px, ação principal 56–64px.
- Decisão nova de design (cor, espaço, componente) é registrada no arquivo de tokens/spec na hora, pra próxima sessão não reinventar diferente.
- Referência real guia a direção (skill 19), mas quem manda no pixel é o token. Copiar cor/espaço de referência direto pra tela sem virar token é proibido.

## Checklist de prova

- [ ] Busca no código: nenhum hex/px de fonte solto fora do arquivo de tokens
- [ ] Espaços só da grade de 4, raios só dos três tokens, fontes só das duas famílias
- [ ] Contraste texto/fundo validado nas telas principais
- [ ] Componente novo passou pela varredura de reuso e entrou no sistema nomeado
- [ ] Screenshot de 3 telas lado a lado: parece um app só, sem slop (skill 15)
- [ ] Trocar um token muda o app inteiro sem quebrar tela nenhuma

## Fontes

Princípios pesquisados em repos/skills gratuitos de design pra agentes de IA (ideia absorvida, sem copiar texto nem código):

- https://github.com/gabrieldcpaiva/hermes-skills-portfolio/blob/HEAD/skills/frontend-design-toolkit/SKILL.md
- https://github.com/hsiangyilu/design-system-builder/blob/HEAD/SKILL.md
- https://github.com/superdesigndev/superdesign-skill
- https://github.com/nicohodt/claude-code-ui-ux-skill
- https://github.com/ihlamury/design-skills
- https://github.com/dembrandt/dembrandt-skills
