---
name: regras-apple-auditoria
description: Auditar tela existente do Kargal com régua concreta tipo HIG da Apple — espaçamento, tipografia, hierarquia, contraste, alvo de toque — entregando lista específica e acionável de detalhes errados, nunca elogio nem adjetivo vago.
---

# Regras Apple — auditoria de tela existente

Uso inteligente não é pedir "deixa premium". É apontar a régua pra tela que já existe e sair com a lista do que está errado, item por item, cada um com conserto executável. Premium é regra concreta cumprida, não adjetivo.

## Como auditar

1. Pegue a tela real: screenshot no tamanho do celular (ou código + print). Auditoria sem ver a tela é chute.
2. Passe pelas lentes abaixo, uma de cada vez, anotando só o que falha.
3. Cada achado sai neste formato, sem exceção:
   - **Onde:** elemento/tela exatos (ex.: "botão Concluir série, tela de treino").
   - **Regra:** a régua quebrada, com número (ex.: "alvo de toque 36px, mínimo 44px").
   - **Conserto:** ação direta (ex.: "subir pra 56px de altura, manter largura").
   - **Gravidade:** bloqueia uso / atrapalha / detalhe.
4. Ordene por gravidade. Nada de lista de elogios pra encher.
5. Corrigiu? Reaudita a mesma tela e risca item por item com print novo.

## As réguas (números, não gosto)

- **Alvo de toque:** mínimo 44×44px; ação principal do treino 56–64px. Alvo menor que o dedo erra na academia, com a mão suada erra mais.
- **Espaçamento:** grade de 4/8px. Margem de tela consistente (16 ou 20px), respiro entre grupos maior que dentro do grupo. Espaço aleatório (13, 27, 31px) é tell de IA.
- **Tipografia:** escala fechada, poucos tamanhos com salto claro entre eles. Título, corpo e legenda distinguíveis sem ler. Número de carga/rep é o maior elemento da tela de série, com algarismos tabulares pra não dançar.
- **Hierarquia:** uma ação principal por tela, visualmente dominante. Se tudo grita (tudo negrito, tudo colorido), nada manda. Secundário recua em peso e cor.
- **Contraste:** texto ≥ 4,5:1 sobre o fundo; texto grande e ícone ≥ 3:1. Cinza claro em fundo escuro "elegante" que não lê no sol da academia reprova.
- **Cor com função:** cor de ação é uma só e significa "toca aqui / estado ativo". Cor decorativa espalhada vira ruído. Estado (feito, descanso, erro) nunca só por cor — junta ícone/texto.
- **Alinhamento:** bordas alinhadas numa grade visível; ícone centrado no próprio espaço, sem colidir com texto vizinho. Desalinhamento de 2px o olho pega antes do cérebro.
- **Área segura e polegar:** ação frequente na zona do polegar (baixo da tela), nada importante colado na borda ou atrás de gesto do sistema.
- **Texto:** rótulo diz o que acontece ("Concluir série", não "OK"). Sem emoji como ícone, sem texto genérico de IA.
- **Movimento:** animação curta, com função (confirmar, guiar o olho), interrompível. Movimento decorativo que atrasa o próximo toque reprova.

## O que NÃO fazer

- Não devolver "ficou premium/moderno/limpo" sem número. Adjetivo sem régua é slop de relatório.
- Não redesenhar a tela inteira na auditoria: primeiro a lista, conserto depois, um item por vez.
- Não copiar visual da Apple (fonte, ícone, material) — a régua é de qualidade, a identidade continua sendo do Kargal.
- Não inventar valor: se não mediu no print/código, escreve "não medido" em vez de chutar.

## Checklist de prova

- [ ] Auditoria feita sobre screenshot real no tamanho do celular
- [ ] Cada achado tem onde + regra com número + conserto + gravidade
- [ ] Alvos de toque ≥ 44px conferidos (principal 56–64px)
- [ ] Contraste medido, não estimado no olho
- [ ] Espaçamentos dentro da grade 4/8px
- [ ] Uma ação principal dominante por tela
- [ ] Reauditoria com print novo riscando os itens corrigidos

## Fontes

- Skill original citada no vídeo: dickwu/apple-design-skill — https://github.com/dickwu/apple-design-skill — grátis, licença MIT (texto das diretrizes é da Apple; a skill é projeto independente, sem afiliação). Baixada em `~/workspace/skills-originais/apple-design/` na máquina da Muse.
- Apple Human Interface Guidelines — https://developer.apple.com/design/human-interface-guidelines/
- Esta skill é versão aprendida, escrita com palavras próprias e adaptada ao Kargal; não copia o texto da original.
