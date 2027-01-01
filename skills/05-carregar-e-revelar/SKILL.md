---
name: carregar-e-revelar
description: Skeleton com brilho no tamanho final do conteúdo e revelação suave quando o dado chega, sem salto de layout. Use ao carregar exercício 3D, lista de exercícios, histórico ou qualquer card que espera rede/cache no app de academia.
---

# Carregar e revelar

## O que é

Enquanto o conteúdo não chegou, a tela já mostra o **esqueleto dele no tamanho final**: blocos neutros onde vão ficar imagem, título e linhas, com um brilho suave atravessando. Quando o dado chega, o conteúdo real **revela no mesmo lugar**, com fade curto. Nada pula, nada muda de tamanho, ninguém vê tela branca nem spinner solto no meio.

A ideia: o usuário entende em 1 segundo o que vai aparecer ali e onde. O brilho só diz "tá vindo", ele não é enfeite.

## Onde usar no app de academia

- **Exercício 3D sob demanda**: o canvas ocupa ~60% da tela. Enquanto o modelo baixa, skeleton exatamente desse tamanho (mesma altura, mesmo raio), com nome e músculos já visíveis se os metadados já tiverem chegado. Chegou o 3D, revela com fade de 200ms por cima do skeleton.
- **Biblioteca dos 684 exercícios**: primeira carga da lista mostra 6–8 linhas skeleton (miniatura + 2 linhas de texto) na altura exata da linha real. Filtro/busca depois disso é instantâneo e local — sem skeleton de novo.
- **Histórico e progresso**: cards de treino e gráfico com skeleton do mesmo tamanho enquanto lê o IndexedDB.
- **Miniatura de exercício** que baixa sob demanda: bloco neutro do tamanho final, imagem revela com fade ao carregar.

## Onde NÃO usar

- Ação que responde na hora (check de série, +/− de kg/reps, filtro local): é instantânea, skeleton ali só atrasa e irrita. Frequência manda: visto 100x/dia não espera animação.
- Carregamento que dura menos de ~150ms: nem mostra skeleton, senão pisca. Espera 150ms antes de exibir; se chegou antes, revela direto.
- Skeleton em tudo ao mesmo tempo: home inteira piscando brilho é cara de template. Só o bloco que realmente espera.
- Como desculpa pra tela lenta: se passa de ~3s, mostra mensagem com opção de tentar de novo, não brilho infinito.
- Nunca skeleton com tamanho diferente do conteúdo final — isso é salto de layout disfarçado.

## Como fazer

**Estrutura**
- Container com tamanho final travado desde o início (altura/largura ou aspect-ratio definidos). Skeleton e conteúdo ocupam o mesmo espaço, um por cima do outro (absoluto) ou troca sem mudar o fluxo.
- Skeleton = blocos sólidos em tom neutro próximo da superfície (grafite um degrau acima do fundo), raios iguais aos do conteúdo real. Sem borda colorida, sem glass, sem glow.
- Brilho: faixa de luz suave (gradiente de transparência, não cor) atravessando os blocos via `transform: translateX`, em loop de 1,2–1,6s, ease-in-out. Um brilho só por bloco, todos sincronizados na mesma tela.
- Só `transform` e `opacity`. Proibido animar width/height/top/left e `transition: all`.

**Timing**
- Atraso pra mostrar skeleton: 150ms (evita piscar em carga rápida/cache).
- Revelação: conteúdo entra com opacity 0→1 em 180–240ms, ease-out forte `cubic-bezier(.16,1,.3,1)`; skeleton sai junto no mesmo tempo. Sem deslocar, sem scale — conteúdo não "pula" pra dentro.
- Lista: revelar em cascata curta, stagger de 35–50ms só nos 8 primeiros itens, teto ~300ms. O resto aparece direto.
- Imagem/3D: revela só quando estiver pronto de verdade (modelo carregado e primeiro frame renderizado), não quando o download "quase" acabou.

**Erro volta ao estado anterior**
- Se falhar (rede, modelo corrompido): skeleton sai, entra estado de erro no mesmo espaço — texto curto + botão "Tentar de novo". No exercício 3D, fallback é imagem 2D + texto do exercício, nunca tela branca.
- Tentar de novo volta pro skeleton no mesmo lugar, sem recarregar a tela inteira e sem perder o que já estava preenchido (séries, filtros, rolagem).

**Reduced-motion**
- Sem brilho atravessando: skeleton parado, revelação vira fade ≤150ms ou troca seca.

**Acessibilidade**
- Região com `aria-busy="true"` enquanto carrega e texto sr-only "Carregando…". Ao revelar, `aria-busy="false"`. Skeleton é decorativo: `aria-hidden="true"` nos blocos.

## Checklist de prova

- [ ] Screenshot/vídeo real: skeleton tem exatamente o tamanho do conteúdo final (comparar antes/depois, zero salto de layout).
- [ ] Carga rápida (cache) não pisca skeleton.
- [ ] Exercício 3D: skeleton no lugar do canvas, revela com fade ao primeiro frame, nome/músculos não esperam o modelo.
- [ ] Lista dos 684: skeleton só na primeira carga; busca/filtro depois é instantâneo.
- [ ] Erro simulado (modo avião): cai pra erro/fallback 2D com "Tentar de novo", sem tela branca e sem perder estado.
- [ ] Brilho só em transform/opacity, um por bloco, sincronizado; reduced-motion desliga o brilho.
- [ ] Testado no celular (Redmi), não só no PC.
