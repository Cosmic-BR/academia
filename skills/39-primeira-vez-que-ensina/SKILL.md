# 39 — Primeira vez que ensina (onboarding interativo)

Abrir o app pela primeira vez não pode jogar a pessoa numa tela pronta sem caminho. Ensinar fazendo, em poucos toques, sem manual longo e sem cadastro forçado.

## Correção antes de tudo: tela inteira e print liberado
- Respeitar área segura do Android (status bar, câmera/notch, barra de gestos): nada cortado, nenhum botão atrás da barra, em gestos e em 3 botões, com fonte do sistema aumentada.
- Um dono só pros insets (CSS com fallback nativo injetado), `viewport-fit=cover`, altura sem `100vh` puro, shell com rolagem interna e barra inferior como último filho, não fixa por cima do conteúdo.
- Screenshot e gravação de tela liberados em todas as telas de uso. Remover `FLAG_SECURE` do app inteiro; segurança (skill 38) não é bloquear print de treino.

## Primeira abertura (curta, pulável, uma decisão por tela)
1. Boas-vindas com o boneco 3D + 1 frase do que o app faz. Botões: "Sou iniciante, me guia" e "Já treino, quero montar sozinho". Sem conta: "Treinar sem conta" em destaque.
2. Objetivo (ganhar músculo / força / perder peso / só registrar), nível em faixas concretas (nunca treinei / menos de 1 ano / 1–3 / mais de 3), onde treina (academia completa / simples / em casa), dias por semana e descanso padrão. "Pular" sempre visível, progresso "2 de 5", eco curto da resposta anterior.
3. Entrega: primeiro treino pronto (corpo inteiro, 5–6 exercícios) com "Usar esse treino" e "Montar o meu". Nunca tela vazia como recompensa.

## Ensinar fazendo
- Tour de 3 gestos no 3D real: girar o modelo, tocar num músculo, abrir um exercício. Pulável, ~20 segundos.
- Primeiro treino guiado: 1 dica por tela, colada no botão que explica ("Terminou a série? Toca aqui"), no máximo 5 dicas no fluxo; depois que fez uma vez, a dica some pra sempre.
- Permissão de notificação/alarme só no primeiro descanso, com 1 frase do porquê. Nunca na abertura.
- Todo estado vazio ensina: frase + botão que resolve ("Nenhum treino ainda" + "Começar agora"). Nunca "nenhum item encontrado" sozinho.
- Checklist na home até completar: fazer o primeiro treino, favoritar um exercício, ajustar o descanso. Some depois; "Ver tutorial de novo" fica nas configurações.
- Uma ação principal por tela, botão grande embaixo, rótulo de texto sempre visível na navegação, linguagem simples sem jargão (kg × repetições; volume/RPE escondidos).

## Prova (gate)
- Instalação limpa no celular físico: primeira tela íntegra, nada cortado.
- Print funciona nas telas principais.
- Pessoa que nunca viu o app: primeira ação óbvia em até 5 segundos, monta treino, registra 1 série e vê o descanso contar, sem ajuda externa.
- Fechar e reabrir não repete tutorial e mantém perfil/treino.
- Qualquer item falhando = não entrega, volta pra correção.
