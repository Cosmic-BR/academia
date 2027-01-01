---
name: estilos-de-botao
description: Os 8 estilos de botão em alta (Glass, Liquid Glass, Neumorphic, Brutalist, Aurora Glow, Clay, Tactile 3D, Morphing) — o que cada um é, quando usar e quando NÃO usar no Kargal (app de academia no celular, uma mão, sem slop), com estados e alvo de toque fechados.
---

# Estilos de botão — escolher sem cair no slop

Botão no Kargal não é enfeite: é o que a pessoa aperta com a mão suada, no meio da série, sem olhar direito. Estilo bonito que atrasa, confunde ou some no fundo é botão quebrado. Esta skill traduz os 8 estilos da moda pra regra de uso real.

## Regras que valem pra qualquer estilo

- **Alvo de toque:** botão principal (concluir série, iniciar/pausar descanso) **56–64px de altura**, largura total ou quase. Secundário mínimo 48px. Nunca botão de ação importante menor que isso, por mais bonito que fique.
- **Um estilo por tela.** Misturar glass + clay + brutalist na mesma tela é cara de IA testando efeito. O estilo escolhido vira token do design system (skill 21) e repete igual no app inteiro.
- **Contraste primeiro:** texto/ícone do botão ≥ 4,5:1 contra o fundo dele, e o botão inteiro precisa se destacar do fundo da tela sem depender de brilho. Se tirar o efeito e o botão sumir, o estilo falhou.
- **Resposta imediata:** apertou, muda na hora (skill 11/23). Nenhum estilo pode atrasar o feedback — blur pesado e sombra animada que engasgam no celular comum estão proibidos (skill 17).
- **Sem emoji como ícone** dentro do botão; ícone próprio, centrado, sem colidir com o texto (skill 16).

## Os 8 estilos

### 1. Glass (vidro fosco)
Fundo translúcido com blur do que está atrás, borda clara fina.
- **Usar:** barra flutuante sobre o boneco 3D (controles do player), chip sobre foto/vídeo. Só onde tem algo atrás pra desfocar.
- **Não usar:** botão principal de série, botão sobre fundo liso (vira cinza lavado, sem contraste), lista de exercícios (blur em 30 itens derruba o FPS).
- **Freio:** no máximo 1–2 superfícies glass por tela; blur fixo, nunca animado.

### 2. Liquid Glass (vidro líquido)
Glass com refração nas bordas, brilho que se move, sensação de gota.
- **Usar:** quase nada no Kargal. No máximo um detalhe de marca (logo/login) se a identidade pedir.
- **Não usar:** qualquer botão de ação. É o estilo mais "cara de IA 2026" da lista, custa performance e distrai no treino.
- **Freio:** se usar, estático, sem animação contínua, e nunca no caminho do treino.

### 3. Neumorphic (neumorfismo)
Mesma cor do fundo, sombra clara de um lado e escura do outro, botão "afundado" ou "saltado" da superfície.
- **Usar:** controle pequeno e calmo fora do treino (ex.: toggle de configuração), se a identidade for essa.
- **Não usar:** botão principal — contraste baixo por natureza, some com luz da academia e pra quem enxerga mal. Estado apertado fica quase invisível.
- **Freio:** se entrar, borda ou diferença de cor mínima pra separar do fundo; nunca sozinho segurando ação importante.

### 4. Brutalist (brutalista)
Bloco sólido, borda grossa preta, sombra dura deslocada, tipografia forte, zero arredondamento fofo.
- **Usar:** combina com academia (peso, ferro, direto). Botão principal sólido com borda 2px e sombra dura de 4px funciona, lê de longe e não tem cara de IA.
- **Não usar:** em tudo ao mesmo tempo (cansa); sombra dura em botão pequeno vira sujeira.
- **Freio:** uma cor de ação só; sombra dura some/encolhe no apertado (botão "desce" pra sombra), dando feedback físico claro.

### 5. Aurora Glow (brilho aurora)
Gradiente colorido difuso atrás/ao redor do botão, halo luminoso.
- **Usar:** praticamente nada. É o tell número 1 de slop (skill 15/24): gradiente roxo-azul com glow.
- **Não usar:** botão de série, login, card, fundo. Se a tela precisa de glow pra chamar atenção, a hierarquia tá errada (skill 22).
- **Freio:** exceção única — celebração pontual (recorde batido) fora do botão, curta, e mesmo assim preferir cor sólida da identidade.

### 6. Clay / Claymorphism (massinha)
Volume fofo, cantos bem redondos, sombra interna clara + externa suave, cara de brinquedo 3D.
- **Usar:** app infantil ou casual — não é o Kargal. No máximo ilustração/mascote, nunca botão de treino.
- **Não usar:** botão principal (parece mole, não passa confiança pra registrar carga), texto pequeno dentro (o volume rouba leitura).
- **Freio:** se a identidade um dia for fofa, clay só em elemento decorativo grande, alvo continua 56–64px.

### 7. Tactile 3D (3D tátil / "botão físico")
Botão com "parede" inferior (borda de baixo mais grossa/escura), como tecla de verdade; apertar afunda de verdade.
- **Usar:** **recomendado pro botão principal do Kargal** junto do brutalista: concluir série, iniciar descanso. Feedback físico óbvio, funciona com uma mão, sem depender de cor.
- **Não usar:** botão pequeno de lista (a parede vira ruído); parede alta demais (acima de ~6px) vira caricatura.
- **Regra:** parede 4–6px; apertado = botão desce a altura da parede e a parede some; transição ≤ 100ms (skill 11).

### 8. Morphing (botão que se transforma)
Botão muda de forma pra virar outra coisa: vira barra de progresso, vira campo de busca, vira confirmação.
- **Usar:** já coberto pelas skills 06 (botão vira progresso) e 08 (busca que abre). Vale onde a transformação explica o estado (salvando treino, enviando).
- **Não usar:** morph decorativo sem mudança de estado; morph que muda o tamanho do alvo no meio do toque (a pessoa erra o segundo toque).
- **Freio:** durante o morph, alvo travado; erro volta ao botão original sem perder dado (skill 06).

## Recomendação pro Kargal (resumo)

| Uso | Estilo |
|---|---|
| Botão principal (série/descanso) | Tactile 3D ou Brutalist, cor sólida da identidade, 56–64px |
| Controle sobre o 3D | Glass com freio (1–2 por tela) |
| Salvar/enviar | Morphing (skill 06) |
| Configuração calma | Sólido discreto; Neumorphic só com borda de separação |
| Nunca no caminho do treino | Liquid Glass, Aurora Glow, Clay |

## Estados obrigatórios (todo botão, qualquer estilo)

1. **Normal:** cor de ação sólida, texto legível, alvo 56–64px (principal) / ≥48px (secundário).
2. **Apertado:** mudança visível imediata — desce (tactile/brutalist), escurece ou encolhe levemente (scale 0,97–0,98). Sem esperar soltar o dedo.
3. **Desabilitado:** dessaturado e com contraste reduzido, mas ainda legível; não some. Se a pessoa tocar, nada acontece — e idealmente a tela explica o porquê (ex.: "preenche a carga primeiro").
4. **Carregando:** morph pra progresso com % real ou spinner dentro do próprio botão, texto trocado ("Salvando…"), toque travado pra não duplicar. Erro volta ao estado normal com os dados intactos.
5. **Concluído (quando aplica):** confirmação curta no próprio botão (check + texto), depois volta ou avança — sem coração líquido no check de série (skill 10).

## Checklist de prova

- [ ] Um estilo só por tela, vindo do token do design system
- [ ] Botão principal 56–64px, secundário ≥48px, testado com uma mão
- [ ] Contraste do texto ≥ 4,5:1 e botão se destaca sem depender de brilho/blur
- [ ] Glass no máximo 1–2 superfícies, blur nunca animado, nenhum glass em lista
- [ ] Zero Aurora Glow / Liquid Glass / Clay em botão de ação
- [ ] Estados normal, apertado, desabilitado e carregando visíveis e distintos
- [ ] Feedback do apertado imediato (≤100ms), sem engasgo no celular comum
- [ ] Ícone próprio centrado, sem emoji, sem colidir com o texto
- [ ] Screenshot real auditado com a skill 24 antes de entregar

## Fontes

- Vídeo do TikTok de @aletmp sobre 8 estilos de botão 2026 (Glass, Liquid Glass, Neumorphic, Brutalist, Aurora Glow, Clay, Tactile 3D, Morphing) — vídeo sem skill/repositório citado; esta skill é instrução própria, adaptada ao Kargal a partir da explicação dele.
- Skills irmãs desta pasta: 06 (botão vira progresso), 08 (busca que abre), 11 (fluidez), 15/24 (anti-slop), 16 (ícones e alvo), 17 (performance), 21 (design system), 23 (fluidez e gestos).
