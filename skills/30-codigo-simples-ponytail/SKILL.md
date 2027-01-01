---
name: codigo-simples-ponytail
description: Escrever a menor solução que resolve de verdade no Kargal — reaproveitar o que já existe, nada de abstração/dependência à toa, apagar mais do que adicionar. Simplicidade nunca corta segurança, dado do usuário nem o que foi pedido.
---

# Código simples (jeito Ponytail) — Kargal

O melhor código é o que não precisou ser escrito. Problema pequeno, solução pequena: o exemplo clássico é pedir um seletor de data e receber 335 linhas de calendário feito à mão, quando o navegador já tem um pronto e 10 linhas resolvem. No Kargal vale igual: timer, gráfico, lista, formulário — quase sempre a plataforma, o navegador ou o próprio app já fazem.

## Antes de escrever qualquer coisa

1. Leia o pedido e o código que a mudança toca, incluindo quem chama aquilo. Preguiça é na solução, nunca em entender o problema.
2. Liste onde a mudança precisa chegar (tela, dado salvo, teste, exportação) pra não resolver metade.

## A escada — pare no primeiro degrau que resolve inteiro

1. **Precisa existir?** Opção, tela ou flexibilidade que ninguém pediu: não faz, e avisa em uma linha que pulou.
2. **Já existe no Kargal?** Componente, função ou padrão parecido: reaproveita do jeito que o resto do app usa. Nada de segundo formatador de kg, segundo timer, segundo botão.
3. **A plataforma já faz?** Navegador/celular nativo primeiro: `input type="date/time"`, vibração, notificação, compartilhamento, rolagem, animação CSS. Não reconstruir à mão o que o aparelho já entrega.
4. **Uma dependência já instalada faz?** Usa ela. Dependência nova pra economizar poucas linhas: não entra.
5. **Cabe numa linha legível?** Escreve a linha — legível, não código golfado que ninguém entende depois.
6. **Só então:** o mínimo de código que resolve, direto, sem camada no meio.

## Regras do dia a dia

- Sem abstração pra um uso só: função/classe/módulo novo só quando já existem pelo menos dois usos reais, não um uso e um "talvez".
- Sem arquivo novo se cabe no arquivo que já trata daquilo; sem configuração pra valor que nunca muda; sem opção pra escolha que ninguém vai fazer.
- Apagar mais do que adicionar é sinal de bom trabalho: código morto, duplicado ou substituído sai na mesma mudança, não fica "por garantia".
- Mudança pequena e completa vence mudança grande e pela metade: resolve o pedido inteiro, só ele, e para.
- Lógica com ramificação, conta (carga, volume, recorde), parser ou sincronização ganha um teste pequeno junto. Tela simples e texto não precisam.
- Ao entregar, diga em uma ou duas linhas o que pulou de propósito e qualquer risco que ficou — sem textão.

## Onde simplicidade NÃO pode cortar

Cortar aqui não é simplicidade, é defeito:

- **Segurança e conta:** login, senha, sessão, permissão — validação completa, sem atalho.
- **Dado do usuário:** treino, carga, perfil e histórico nunca se perdem por economia de código; erro de rede/sincronização trata sem apagar nada (offline sobe depois, como manda a skill 20).
- **Validação na borda:** o que vem de fora (formulário, importação, servidor) é conferido antes de entrar.
- **Erro que evita perda:** tratamento de erro que protege dado fica; o que sai é classe de erro pra erro impossível.
- **Acessibilidade e toque:** alvo grande, contraste e leitura por leitor de tela não são enfeite (skills 16 e 26).
- **O que foi pedido explicitamente:** se o dono pediu, faz — simplicidade corta o que ninguém pediu, não o pedido. Se houver jeito menor, mostra em uma linha e deixa ele escolher.

## Checklist de prova

- [ ] Desci a escada e parei no primeiro degrau que resolve inteiro
- [ ] Nenhuma dependência nova pra poucas linhas
- [ ] Nenhuma abstração/arquivo/opção pra uso único ou "talvez depois"
- [ ] Reaproveitei o que o Kargal/plataforma já tinha em vez de reconstruir
- [ ] Código morto/duplicado removido na mesma mudança
- [ ] Segurança, dado do usuário, validação e acessibilidade intactos
- [ ] Lógica com conta/ramificação tem teste pequeno
- [ ] Entrega diz em 1–2 linhas o que pulou e o risco que ficou

## Fontes

- Repo original (grátis, licença MIT): https://github.com/DietrichGebert/ponytail — baixado em `~/workspace/skills-originais/ponytail/` na máquina da Muse; esta skill é versão aprendida própria pro Kargal, não cópia do texto original.
- Vídeo do TikTok que citou a Ponytail (transcrição em `~/workspace/app-academia/videos-novos/v2/transcricao.txt`).
