---
name: seguranca-basica
description: Checklist obrigatória de segurança básica do Kargal — conta, perfis, sincronização, importação de backup, upload e IA. Use antes de publicar ou entregar qualquer parte com login, dado do usuário ou API, provando item a item.
---

# Segurança básica do Kargal

Regra do dono (2027-01-01): todo site e aplicativo dele passa por esta checklist. IA escreve o código, a responsabilidade continua nossa. Nunca declarar "seguro" sem prova por item: cada item termina em **SIM provado**, **NÃO** ou **NÃO SE APLICA** com o motivo escrito.

## Os 11 itens

1. **Autenticação nas rotas** — toda rota de API/dado logado confere quem é no servidor. Esconder botão na tela não é segurança. Sem conta, o treino local continua funcionando, mas dado local nunca vira acesso à conta de ninguém.
2. **Token com expiração** — JWT/sessão curta, refresh rotativo e revogável, nunca token eterno. Sair da conta invalida a sessão de verdade.
3. **Rate limit no login** — limite de tentativas com bloqueio progressivo no servidor (login, cadastro, recuperação de senha e código de convite, se existir). Trava só no cliente é fricção, não segurança: declarar isso, nunca vender como proteção.
4. **Senha com hash** — Argon2 ou bcrypt, nunca texto puro nem MD5. Se um provedor de login resolve, não guardar senha nenhuma.
5. **Isolamento entre usuários** — ninguém vê treino, perfil ou histórico de outro. Testar trocando ID de conta/perfil/treino na mão e receber negação (IDOR). Vários perfis da mesma conta continuam separados entre si.
6. **Nenhuma chave exposta** — chave de API/segredo nunca no front, no app nem no GitHub (este repositório fica público enquanto o Codex lê). Segredo só no servidor/proxy; vazou, rotaciona na hora.
7. **Input validado** — servidor valida tipo, tamanho e faixa de tudo que chega (nome, carga, reps, JSON importado). Na tela, texto do usuário entra escapado, nunca `innerHTML` cru.
8. **Upload com limite** — importar backup JSON e foto futura têm limite de tamanho e tipo conferido de verdade (extensão + conteúdo), nome aleatório e nada executável. JSON gigante ou torto é recusado sem apagar o que já existe.
9. **Erro genérico pro usuário** — mensagem simples em português ("não deu pra entrar, confere e tenta de novo"); stack, SQL, caminho de arquivo e detalhe interno só em log privado.
10. **Teto de gasto em IA** — se um dia entrar IA (coach, foto, dica), quota por usuário/dia e teto total com alerta. Estourou, para de chamar; nunca cobra surpresa.
11. **Backup testado** — exportar/importar JSON desde o MVP e restaurar de verdade num aparelho limpo antes de entregar. Backup que nunca foi restaurado não conta. Conta/sincronização não apaga o dado local sem avisar.

## Como provar antes de entregar

- Rodar o teste de cada item aplicável e guardar o resultado (print/log curto), não só afirmar.
- Item que depende de conta, chave ou serviço pago do dono: deixar pronto e pendente dele, nunca criar conta nem gastar sem ordem.
- Achou falha: corrige antes de publicar. Segurança invisível pode entrar com prova; mudança visual continua precisando de aprovação como imagem.

## Fontes

- Vídeo do TikTok @codansoficial, "Fiz o meu sistema com Claude Code e fui invadido!" (78s, 2026-12-11), enviado pelo dono em 2027-01-01. O vídeo não traz skill nem repositório; a checklist acima é adaptação própria pro Kargal.
