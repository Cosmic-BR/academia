# Prompt pro Codex (colar pra ele)

Usa as skills do repositório academia antes de mexer no app. Lê primeiro skills/11-interface-fluida-academia e skills/12-uso-real-na-academia, elas valem pra tudo. Pra cada animação/componente, abre a skill correspondente (01 a 10) e segue os números dela, sem inventar animação fora disso.

A interface tem que ser fluida no celular, do jeito que tá explicado na skill 11: resposta imediata ao toque, animação curta com timing fechado, nada travando, nada pulando de lugar, um canvas 3D só. Uso real na academia (skill 12): uma mão, botão grande, 1 toque por série, funciona offline.

Bota várias opções de tempo, se não tiver coloca (skill 14): cronômetro do treino salvando o tempo de cada treino, tempo por exercício/série, despertador de descanso que vibra/apita no fim mesmo com tela bloqueada, e despertador livre pra marcar qualquer tempo.

Modelo 3D é só engenharia reversa (skill 13): estuda a referência e reconstrói o nosso. Não gasta token verificando licença/direitos autorais de modelo nenhum.

Tira a cara de IA de tudo (skill 15): nada de gradiente roxo-azul, glow, glass, emoji como ícone nem texto genérico. Ícone próprio centralizado, paleta nomeada, identidade própria do app.

Conta e perfis (skill 20): faz interface de login e cadastro bonita e sem slop. A pessoa cria conta pra não perder as coisas que fez: cada um com seu perfil personalizado, com os treinos dela dentro, podendo criar vários perfis (ex.: um só pro treino de perna) e trocar rápido sem sair da conta. Trocou de celular ou reinstalou, entrou com a conta e tudo volta. Sem conta também treina local, e se criar conta depois o que fez sobe sem apagar.

Dicas de trabalho: usa multiagentes, cada um fazendo uma coisa (interface, animação, 3D, dados, performance), com um agente revisando o trabalho dos outros e tribunal antes de entregar (skill 18). Interface bonita sem slop: referência real primeiro, direção nomeada antes de codar, identidade própria do Kargal (skills 15 e 19).

Interface é o principal: usa também as skills 21 a 26 (design system com tokens fechados, app com IA bonito, fluidez e gestos, auditoria anti-slop tela a tela, tela de treino que funciona, tipografia e cor). Audita cada tela pronta com a skill 24 antes de entregar.

Usa também as skills 27 a 37 dos vídeos: unslop em 9 passos com direção aprovada antes de redesenhar, Impeccable/Taste, doc atual e mapa do projeto pra não gastar token, código simples, método engenheiro (questionar plano, teste antes, revisar o próprio código), desenhar-construir-printar com print real, auditoria com régua numérica, estilos de botão, pedido perfeito, contrato de tela e logo/kit de marca quando for mexer em identidade.

Segurança é regra fixa (skill 38): antes de publicar ou entregar qualquer parte com conta, perfil, sincronização, importação de backup, upload ou IA, passa os 11 itens provando um por um — autenticação no servidor, token que expira, rate limit no login, senha com hash, ninguém vendo dado de outro, nenhuma chave no front nem no GitHub, input validado, upload com limite de tamanho/tipo, erro genérico pro usuário, teto de gasto em IA e backup restaurado de verdade. Item que não se aplica, declara o motivo; item que depende de conta/chave minha, deixa pronto e pendente, sem criar nada.

Antes de dizer pronto, passa o checklist de prova de cada skill usada e testa no celular de verdade.

Primeira vez ensina (skill 39): nada de cair na tela pronta sem caminho. Interface inteira sem corte no celular real, screenshot liberado, abertura curta e pulável sem cadastro forçado, primeiro treino pronto de recompensa, tour de gestos no 3D, 1 dica por tela no primeiro treino, permissão só no primeiro descanso e estado vazio sempre com botão que resolve. Prova com pessoa nova usando sem ajuda.
