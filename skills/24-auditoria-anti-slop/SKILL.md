---
name: auditoria-anti-slop
description: Auditoria prática anti-slop tela a tela do Kargal — nota, severidade por tell, corrigir/conferir, slop de 2ª ordem e relatório de aprovação. Use depois da skill 15 (bans), antes de entregar qualquer tela, e pra revisar tela pronta.
---

# Auditoria anti-slop (tela a tela)

A skill 15 diz o que é proibido. Esta aqui é o **processo de prova**: como auditar, dar nota, corrigir sem quebrar e só aprovar com evidência. Tell não é prova de que IA fez — é evidência de decisão que ninguém tomou. O conserto não é banir mais palavra (isso só empurra pro próximo visual genérico), é trocar cada tell por decisão específica do Kargal.

## Passo a passo

1. **Escopo**: lista as telas da vez (ex.: login, hoje, exercício 3D, descanso, histórico). Uma auditoria por tela, nunca "o app em geral".
2. **Evidência**: screenshot real no celular (largura de verdade) + código da tela. Sem screenshot, item vira `NÃO VERIFICADO` — nunca aprovado de memória.
3. **Varredura**: procura os tells da tabela abaixo no screenshot e no código (`gradient`, `backdrop-blur`, `rounded-2xl` repetido, emoji, fonte padrão). Anota arquivo/linha ou posição na tela de cada achado.
4. **Classifica**: cada tell é **CORRIGIR** (tem que zerar) ou **CONFERIR** (precisa de veredito humano com motivo escrito pra ficar).
5. **Lista do que fica**: antes de mexer, anota o que está certo e não pode quebrar (função, botão, dado, fluxo). Corrigir visual não pode apagar função.
6. **Corrige**: um tell por vez, trocando pelo padrão da direção do Kargal (paleta nomeada, fonte, raio, ícone próprio). Nada de trocar roxo-azul por creme-terracota ou preto-verde-ácido sem motivo — isso é slop de 2ª ordem.
7. **Repara o estrago**: tirar tell quebra coisa — grade que segurava número, classe morta, texto que muda de linha, ícone que desalinhou. Conferir alinhamento, espaçamento e ícone centrado sem colisão depois de cada remoção.
8. **Reaudita**: screenshot novo da mesma tela, mesma varredura. CORRIGIR tem que estar zerado. Só então dá a nota.

## Tells pra procurar (além dos bans da skill 15)

| Tell | Severidade | Correção |
|---|---|---|
| Gradiente roxo-azul / texto em gradiente | CORRIGIR | Cor sólida da paleta; ênfase com peso/tamanho |
| Glass/blur em tudo, glow, orbe borrado de fundo | CORRIGIR | Superfície sólida; glass/glow no máximo 1–2 elementos com motivo |
| Emoji como ícone, check em círculo tingido | CORRIGIR | Ícone próprio, um traço só, centrado |
| Cards iguais (mesmo raio/sombra/borda), card dentro de card | CORRIGIR | Hierarquia de verdade: 1 elemento manda, resto menor |
| Tudo centralizado, 3 cards iguais em fila | CONFERIR | Alinhar à esquerda, tamanhos diferentes por importância |
| Eyebrow maiúsculo sobre todo título, rótulo mono, `01 / 02 / 03` | CONFERIR | Só se for sistema nomeado do Kargal, não enfeite |
| Uma palavra colorida no título, ponto final em todo headline | CONFERIR | Ênfase só onde carrega sentido |
| Fonte padrão (Inter/Roboto/sistema) em tudo, sem fonte de título | CORRIGIR | Fonte do Kargal com escala; número de carga/rep manda |
| Raio gigante em tudo, sombra mole em tudo | CONFERIR | 1–2 raios por papel; sombra só marca elevação real |
| Fade/slide igual em toda seção, animação de enfeite | CORRIGIR | Movimento só responde ao toque (skills 01–10) |
| Texto vago ("eleve seu treino", "sua jornada") | CORRIGIR | Texto diz o que a tela/botão faz, direto |
| Número, avaliação ou logo inventado, urgência falsa, placeholder esquecido | CORRIGIR | Porta da honestidade: sem fonte, sai. Nada inventado |
| Slop de 2ª ordem: creme+terracota, preto+verde-ácido, jornalzinho | CONFERIR | Visual que tenta "não parecer IA" também é genérico; motivo ou sai |
| Tela vazia/erro/onboarding de template (kit de dashboard pronto) | CONFERIR | Estado vazio/erro com a cara e a voz do Kargal |

## Nota da tela

Conta por elemento (elemento com 2 tells conta 1 vez, na severidade maior). Tell da tela inteira conta 1 vez.

- **10** — zero CORRIGIR, zero CONFERIR sem motivo, teste da troca de logo passa (tira nome/logo: não parece outro app de treino).
- **8–9** — zero CORRIGIR, 1–2 CONFERIR com motivo escrito. Pode entregar.
- **6–7** — 1 CORRIGIR ou CONFERIR sem motivo. Não entrega, corrige antes.
- **≤5** — 2+ CORRIGIR, ou qualquer prova inventada. Refaz a tela a partir da direção, não remenda.

Gate duro, nota nenhuma salva: contraste ilegível, foco invisível, layout quebrado no celular, dado inventado, função quebrada na correção. Qualquer um = reprovado.

## Relatório (formato fixo, por tela)

```
Tela: <nome> | Nota: <0–10> | Veredito: APROVADO / CORRIGIR / REPROVADO
Evidência: <screenshot + arquivo>
CORRIGIR: <tell — onde — correção feita> (ou "nenhum")
CONFERIR: <tell — motivo pra ficar ou correção>
Ficou intacto: <funções/dados conferidos depois>
NÃO VERIFICADO: <o que não deu pra provar>
```

Revisor de olhos novos dá a palavra final: quem fez a tela não aprova a própria tela (skill 18).

## Checklist de prova

- [ ] Screenshot real de cada tela auditada, antes e depois
- [ ] CORRIGIR zerado na reauditoria, CONFERIR com motivo escrito
- [ ] Nota e relatório no formato acima, por tela
- [ ] Teste da troca de logo feito
- [ ] Nada quebrado na correção: função, alinhamento, ícone centrado
- [ ] Nenhum número/texto inventado na tela

## Fontes

- elmir-mammadli/ai-deslop (GitHub) — 20 tells visuais + 11 de texto, script de auditoria CORRIGIR/CONFERIR, porta da honestidade, checklist de reparo: https://github.com/elmir-mammadli/ai-deslop
- funboy322/avoid-ai-design (GitHub) — slop de 1ª e 2ª ordem, catálogo de tells, direção tirada do produto: https://github.com/funboy322/avoid-ai-design
- Nutlope/hallmark (GitHub) — gates em camadas (piso/reflexo/acabamento), auditoria em navegador real, revisor de contexto novo: https://github.com/Nutlope/hallmark
- Vanszs/Anti-AI-UI (GitHub) — severidade P0/HIGH, gate de entrega com evidência, teste da troca de logo: https://raw.githubusercontent.com/Vanszs/Anti-AI-UI/main/SKILL.md
- Betadan, "Prompts to make your AI-built app not look AI-generated" (2026) — direção primeiro, tokens travados, conserto por sintoma: https://betadan.kr/en/guide/15
- Capital and Compute, "How to Fix AI Slop in Web Design, Tell by Tell" — as duas ondas de tells e o conserto por decisão nomeada: https://capitalandcompute.net/blog/fix-ai-slop-design/
