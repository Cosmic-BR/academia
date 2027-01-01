---
name: desenhar-construir-printar
description: Loop de prova visual do Kargal — referência/mockup aprovado, construir, screenshot real no tamanho do celular com Playwright (grátis), comparar lado a lado, corrigir e printar de novo. Figma MCP só se já tiver acesso; nunca pagar por isso. Use em toda tela nova ou redesenhada, antes de dizer pronto.
---

# Desenhar → construir → printar → comparar → corrigir

IA não enxerga o que construiu só lendo código. Tela só está pronta quando foi **vista renderizada**, no tamanho do celular, comparada com o que foi aprovado. Este é o loop obrigatório; pular o print é entregar no escuro.

## Ferramentas (preço conferido, sem cadastrar nada)

- **Playwright MCP (Microsoft) — grátis, é o padrão aqui.** Open source Apache-2.0, roda local via `npx @playwright/mcp@latest` (Node 18+), sem conta nem chave. Dá pra IA um navegador de verdade: abre a tela, clica, digita, lê a árvore de acessibilidade, pega erro de console e tira screenshot.
- **Equivalente grátis sem MCP:** script Playwright/Chromium headless tirando screenshot com viewport de celular. Mesmo resultado de prova; MCP só facilita a IA dirigir sozinha.
- **Figma MCP — só se já tiver acesso, nunca pagar.** O servidor remoto oficial funciona no plano gratuito Starter, mas com limite de **20 chamadas de leitura por mês** (dá pra 1–2 telas pequenas). Uso diário exige assento pago: Dev no Professional custa US$ 12/mês no anual (US$ 15 no mensal, 200 chamadas/dia) e Full US$ 16/mês no anual (US$ 20 mensal). O servidor desktop do Figma nem abre no gratuito: exige assento Dev/Full pago. Regra do Kargal: **não assinar, não cadastrar cartão, não gastar os 20 chamados à toa** — se um dia já houver acesso, usa pra ler mockup aprovado; sem acesso, o loop roda igual com mockup em imagem/HTML e Playwright.

## O loop

1. **Referência/mockup aprovado primeiro.** Direção nomeada (skills 19, 21, 22): paleta, fonte, espaçamento, o que manda na tela. Mockup aprovado pelo Goenji antes de aplicar mudança grande. Sem aprovação, não constrói por cima.
2. **Construir uma tela por vez**, com os tokens da skill 21 e os timings da 11. Nada de valor solto inventado na tela.
3. **Printar de verdade.** Playwright (MCP ou script) com viewport de celular — largura entre 360 e 412px, altura de aparelho comum (ex.: 390×844), densidade 2x pra enxergar detalhe. Print da tela **rodando**, não do código nem de descrição.
4. **Printar os estados, não só o bonito:** com dados reais, vazio, carregando, erro, teclado aberto (login/busca), timer de descanso rodando, texto longo/nome grande. Estado que não foi printado é `NÃO VERIFICADO`.
5. **Comparar lado a lado** mockup aprovado × screenshot real, item por item: hierarquia, espaçamento, alinhamento, cor, fonte, raio, ícone **centrado no espaço dele e sem colidir** com vizinho (gate obrigatório), alvo de toque ≥48px (principal 56–64px), número de carga/rep mandando (skill 26).
6. **Listar diferenças por severidade** (como na skill 24): CORRIGIR zera antes de entregar; CONFERIR precisa de motivo escrito pra ficar. Diferença sem lista vira "achei parecido" — não vale.
7. **Corrigir uma diferença por vez** e **printar de novo no mesmo estado e viewport**. Corrigir sem reprintar não prova nada; print novo é a prova.
8. **Testar o toque, não só olhar:** pelo Playwright, clicar no botão principal, completar o fluxo da tela (ex.: marcar série → timer abre), e conferir erro de console = zero. Fluxo que quebra não passa, mesmo bonito.
9. **Repetir até zerar CORRIGIR.** Só então a tela entra na auditoria anti-slop (skill 24) e pode ser mostrada como pronta — com o screenshot junto, nunca só com promessa.

## Regras duras

- Screenshot de desktop largo não prova tela de celular. Viewport errado = prova inválida.
- Não declarar "igual ao mockup" sem os dois lado a lado na mesma largura.
- Não pagar Figma nem qualquer ferramenta pra rodar este loop; Playwright grátis resolve.
- Não gastar chamada do Figma MCP (se um dia houver) com tela que ainda vai mudar; mockup aprovado primeiro, leitura depois.
- Print é do app real com dado realista; placeholder, número inventado ou tela vazia disfarçada reprovam na hora.

## Checklist de prova

- [ ] Mockup/referência aprovado antes de construir (ou mudança pequena declarada)
- [ ] Screenshot real em viewport de celular (360–412px de largura), tela rodando
- [ ] Estados printados: dados, vazio, carregando, erro, teclado/timer quando existirem
- [ ] Comparação lado a lado com lista de diferenças CORRIGIR/CONFERIR
- [ ] Ícones centrados, sem colisão; alvo de toque ≥48px, principal 56–64px
- [ ] Correções reprintadas no mesmo estado/viewport; CORRIGIR zerado
- [ ] Fluxo principal clicado via Playwright, console sem erro
- [ ] Nenhum pagamento/cadastro feito pra ferramenta do loop

## Fontes (conferidas em 2027-01-01, sem cadastro)

- Playwright MCP é da Microsoft, grátis e open source Apache-2.0, roda local com `npx @playwright/mcp@latest`, sem conta/chave: https://agentscamp.com/tools/playwright-mcp e https://vibe-atlas.com/tools/playwright-mcp/
- Figma MCP: remoto grátis no Starter com 20 chamadas/mês; desktop exige assento Dev/Full pago; Professional Dev US$ 12/mês anual (US$ 15 mensal), Full US$ 16/mês anual (US$ 20 mensal): https://better-design.com/blog/figma-mcp e https://hp.addness.com/blog/figma-mcp-server
