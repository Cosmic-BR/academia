---
name: ui-pro-max-e-minimalista
description: O que anti-ui-slop, minimalist-ui, ui-ux-pro-max e web-design-guidelines agregam ao Kargal além das skills 15/19/22/24 — contrato de design com estados, catálogo consultável antes de codar, revisão de código regra a regra e minimalismo editorial como direção opcional.
---

# UI Pro Max, minimalista e contrato de tela (Kargal)

Esta skill não repete: 15 (bans de slop), 19 (referência + direção nomeada), 22 (app com IA bonito), 24 (auditoria no screenshot). Ela traz só o delta das quatro originais estudadas.

## 1. anti-ui-slop → contrato da tela antes do layout
- Antes de desenhar, fechar por escrito: trabalho da tela, usuário, ação principal, conteúdo real e **estados obrigatórios** (vazio, carregando, erro, offline, sucesso, sem permissão). Tela sem estado vazio/erro desenhado não está pronta — é o buraco que a 24 não pega no screenshot feliz.
- Referência é de tela real do mesmo tipo de produto (ex.: registro de série de app de treino), nunca landing page bonita genérica.
- Gate final duro: se a tela serve pra qualquer app trocando o logo, reprova e volta — especificidade do Kargal (carga, rep, descanso, músculo) tem que aparecer na estrutura, não só no texto.
- O catálogo/MCP pago da UIZZE fica fora: a skill grátis basta, referência se busca aberta.

## 2. ui-ux-pro-max → consultar catálogo antes de inventar
- Decisão de estilo/paleta/fonte/gráfico não sai da cabeça: consultar base local pesquisável (estilos, paletas por tipo de produto, pares de fonte, regras de UX, gráfico certo pro dado) e registrar a escolha + motivo.
- Ordem de prioridade fixa quando regra briga: acessibilidade e alvo de toque primeiro, efeito decorativo por último.
- Pro Kargal: gráfico de progresso usa o tipo certo pro dado (carga ao longo do tempo = linha; volume por músculo = barra), nunca gráfico bonito que mente.
- A versão premium paga fica fora; a base MIT grátis cobre.

## 3. web-design-guidelines → revisão do código, não do print
- Depois da auditoria visual (24), revisar o código regra a regra e reportar `arquivo:linha`: foco visível, label em botão só-ícone, autocomplete/erro em formulário (login/cadastro da skill 20), `prefers-reduced-motion`, número com largura fixa (carga não pula), imagem com tamanho reservado (sem salto), toque sem atraso/highlight feio, área segura do celular, estado na URL quando fizer sentido.
- Achado sem linha apontada não conta; corrigir e re-revisar só o trecho.

## 4. minimalist-ui → direção opcional, não padrão
- É uma direção nomeada possível (editorial, monocromático quente, contraste tipográfico, grade plana, cor rara e só com significado, sombra pesada fora) — entra só se for a direção aprovada do Kargal, nunca misturada com outra direção na mesma tela.
- Aproveitar mesmo sem adotar: cor é recurso escasso; hierarquia vem de tamanho/peso/espaço antes de vir de cor; borda fina e superfície plana vencem sombra empilhada.
- Cuidado: minimalismo demais esconde hierarquia em tela densa de treino — validar leitura com dado real (série, carga, timer) antes de fechar.

## Checklist de prova
- [ ] Contrato da tela escrito: trabalho, ação principal, conteúdo real, estados (vazio/carregando/erro/offline/sucesso)
- [ ] Referência de tela real do mesmo tipo, não landing genérica
- [ ] Estilo/paleta/fonte/gráfico consultados em catálogo, escolha e motivo registrados
- [ ] Revisão de código regra a regra com `arquivo:linha`, correções re-revisadas
- [ ] Uma direção só por tela; cor rara e com significado; hierarquia sem depender de cor
- [ ] Nada pago contratado (UIZZE MCP, premium do ui-ux-pro-max fora)

## Fontes (originais grátis, baixadas na máquina da Muse)
- anti-ui-slop — github.com/uizze/uizze (skills/anti-ui-slop), grátis, Apache-2.0 na skill / MIT no repo; MCP de busca é pago e não foi usado
- minimalist-ui — github.com/Leonxlnx/taste-skill-classics (skills/minimalist-skill), grátis, MIT
- ui-ux-pro-max — github.com/nextlevelbuilder/ui-ux-pro-max-skill, grátis, MIT (premium separado e pago, fora)
- web-design-guidelines — github.com/vercel-labs/agent-skills (skills/web-design-guidelines), grátis; repo sem arquivo LICENSE, regras originais em vercel-labs/web-interface-guidelines são MIT
