---
name: performance-celular
description: Performance do Kargal em celular comum — um canvas 3D só, carregamento sob demanda, lista leve e nada travando a interface. Use ao mexer em exercício 3D, biblioteca de 684, imagens e qualquer tela pesada.
---

# Performance no celular

Celular de referência: aparelho comum (Redmi Note 14). Se roda liso nele, roda em qualquer um.

- Um canvas/player 3D só, reutilizado. Nunca um player por card da lista.
- Exercício 3D carrega sob demanda, quando a pessoa abre. Biblioteca lista nome/músculo leve, sem baixar 300 MB de uma vez.
- Lista dos 684: rolagem leve (virtualizar ou paginar), busca filtra na hora sem travar a digitação.
- Animação só transform/opacity. Nada de animar width/height/top que força recálculo da tela inteira.
- Imagem no tamanho que aparece, não gigante escondida em card pequeno.
- Offline-first: treino, histórico e timer funcionam sem internet. Rede é bônus, não requisito.
- Bateria: 3D pausa quando sai da tela ou o app vai pra segundo plano.

## Checklist de prova

- [ ] Abrir exercício, voltar, abrir outro: sem travar nem vazar memória
- [ ] Rolar a biblioteca inteira sem engasgar
- [ ] Modo avião: treino + timer + histórico funcionam
- [ ] Teste no celular real, não só no emulador do PC
