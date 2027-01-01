---
name: doc-atual-e-mapa-do-projeto
description: Antes de usar função de biblioteca, consultar a documentação atual da versão do projeto (Context7 ou doc oficial); antes de ler o projeto inteiro, mapear a estrutura e ler só o pedaço que importa. Economia de token sem perder qualidade.
---

# Doc atual e mapa do projeto

Duas regras simples que evitam os dois erros mais caros de IA programando: inventar função que não existe mais e gastar token lendo arquivo que não precisava.

## 1. Biblioteca: doc atual antes de codar

- Vai usar função, hook, componente ou config de biblioteca (Three.js, framework, UI, banco, auth)? **Consulta a documentação atual primeiro**, da versão que está no projeto — não da memória do modelo, que é foto antiga.
- Jeito preferido: Context7 (grátis, MIT; chave grátis aumenta o limite). Fluxo: resolve o nome da biblioteca pro ID dela, depois pergunta só o tópico exato que vai usar. Pergunta curta e específica ("como pausar e retomar animação no mixer") traz trecho pequeno e certo; pergunta vaga traz doc inteira e queima token.
- Sem Context7 disponível: doc oficial da biblioteca ou o código-fonte dela instalado no projeto (`node_modules`, tipos `.d.ts`). Tipo instalado é verdade da versão exata.
- Conferiu? Usa o nome/parâmetro exatamente como a doc atual mostra. Se a doc contradiz o que tu lembrava, a doc ganha.
- Erro de "função não existe / parâmetro mudou": não tenta variação no chute. Volta pra doc da versão e corrige uma vez só.

## 2. Projeto: mapa antes de leitura

- Antes de abrir arquivo por arquivo, **mapeia**: árvore de pastas, arquivos de entrada, quem importa quem, onde mora cada tela/módulo. Ferramenta tipo Graphify (grátis, Apache-2.0, roda local) gera esse mapa/grafo consultável; sem ela, busca direcionada (grep por nome/símbolo) + lista de arquivos faz o mesmo papel em projeto pequeno.
- Com o mapa na mão, lê **só os arquivos do pedaço que vai mexer** + quem depende deles. Projeto inteiro no contexto é desperdício e ainda piora a resposta (ruído).
- Anota o mapa num arquivo curto do projeto (módulos, entrada, onde fica o quê) e reusa nas próximas sessões em vez de remapear do zero. Mudou estrutura grande, atualiza o mapa.
- Conexão inferida pelo mapa não é fato: antes de mexer em algo crítico, confirma no código real do arquivo. Mapa aponta, código decide.

## 3. Economia de token sem perder qualidade

- Pergunta específica > pergunta ampla, sempre. Contexto pequeno e certo vence contexto grande e vago.
- Não relê o que já leu na sessão; resume decisão tomada em 2–3 linhas e segue.
- Não cola log/arquivo inteiro: cola o trecho do erro + 10 linhas em volta.
- Economizar token nunca é pular verificação: teste, checklist e leitura do arquivo que vai mudar continuam obrigatórios. Corta leitura inútil, não corta prova.

## Checklist de prova

- [ ] Toda função de biblioteca usada foi conferida na doc atual da versão do projeto (ou nos tipos instalados)
- [ ] Nenhuma API inventada de memória; nome e parâmetro batem com a doc
- [ ] Projeto mapeado antes da leitura; só os arquivos do pedaço mexido foram lidos por inteiro
- [ ] Mapa/resumo do projeto salvo pra próxima sessão não remapear do zero
- [ ] Nenhum log/arquivo gigante colado inteiro no contexto
- [ ] Verificação (teste/checklist) feita mesmo economizando token

## Fontes

- Context7 — https://github.com/upstash/context7 (MIT; serviço grátis com limite, chave grátis aumenta; planos pagos pra quota maior/repo privado)
- Graphify — https://github.com/Graphify-Labs/graphify (Apache-2.0; CLI/skill grátis e local; Graphify Cloud é produto separado, pago após trial)
- Vídeo que citou os dois: TikTok @farodev.io, "5 skills/MCP" (transcrição em `~/workspace/app-academia/videos-novos/v2/transcricao.txt`)
