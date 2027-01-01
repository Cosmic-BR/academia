---
name: conta-e-perfis
description: Conta, login e perfis personalizados do Kargal — pessoa cria conta pra não perder o que fez, cada perfil com seus treinos, vários perfis por pessoa. Use na tela de login/cadastro, troca de perfil e salvamento/sincronização.
---

# Conta, login e perfis

A pessoa cria conta pra **não perder as coisas que fez**. Cada um tem seu perfil personalizado, com o treino dela dentro.

## Como funciona

- **Interface de login e cadastro** própria, bonita e sem slop (skills 15 e 19): nome do app, campos claros, botão grande, erro dito em português direto ("senha errada", não código). Nada de tela genérica de login de template.
- **Perfil personalizado**: nome, foto/avatar (opcional), objetivo, e os treinos, cargas, tempos e histórico daquele perfil.
- **Vários perfis por conta**: a pessoa pode criar outro perfil quando quiser — ex.: um perfil só pro treino de perna, outro pro resto. Trocar de perfil é rápido, sem sair da conta, e cada perfil guarda suas coisas separadas, sem misturar.
- **Não perde nada**: trocou de celular, reinstalou, entrou de novo com a conta — perfil, treinos e histórico voltam. Salvar local primeiro (offline funciona) e sincronizar com a conta quando tiver internet.
- **Sem conta também treina**: quem não quiser criar conta usa o app local; se criar conta depois, o que já fez sobe pra conta, sem apagar.
- Senha guardada do jeito certo (hash, nunca texto puro), recuperação de senha funcionando, sair da conta sem apagar os dados locais sem avisar.

## Checklist de prova

- [ ] Criar conta, sair, entrar de novo: tudo voltou
- [ ] Dois perfis na mesma conta, dados separados, troca rápida
- [ ] Treino feito offline sobe pra conta quando a internet volta
- [ ] Tela de login sem slop, erro em português claro
- [ ] Recuperar senha funciona de verdade
