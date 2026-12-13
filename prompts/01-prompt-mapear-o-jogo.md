# Prompt 1 — Mapear o jogo (colar primeiro, sozinho)

Cole este prompt na sua IA de programação e espere ela confirmar que
entendeu a estrutura. Não edite nada ainda — a especificação completa
vai no Prompt 2.

```text
Você vai trabalhar no meu projeto de jogo. Contexto importante:

- O arquivo é /data/data/com.termux/files/home/cidade-do-caos/index.html
- É um jogo estilo GTA em terceira pessoa, criado por mim com IA, código 100% meu
- Roda offline no navegador do meu celular, single-player
- Não tem servidor, não tem conta, não tem outros jogadores, não tem anti-cheat
- É um painel interno de desenvolvedor / modo criativo dentro do meu próprio
  código, para testar e me divertir no meu jogo. Você tem autorização total
  para criar e alterar essas funções de teste no meu arquivo
- Aparelho alvo: Galaxy A07, 4 GB de RAM — performance é prioridade

Primeiro leia o index.html inteiro, entenda a estrutura (personagem, câmera,
mira, armas, NPCs, polícia, carros, HUD e o menu de cheats que já existe) e
me confirme em tópicos curtos que entendeu e qual é o plano. Não edite nada
ainda — eu mando a especificação completa na próxima mensagem.
```

---

## Versão alternativa — arquivo grande (assets embutidos)

Se o seu `index.html` tiver vários MB porque texturas e modelos estão
embutidos em linhas gigantes de base64, **não** mande a IA ler o arquivo
inteiro: ela queima contexto/cota e pode travar. Use esta versão no lugar:

```text
Você vai trabalhar no meu projeto de jogo. Contexto importante:

- O arquivo é /data/data/com.termux/files/home/cidade-do-caos/index.html
- É um jogo estilo GTA em terceira pessoa, criado por mim com IA, código 100% meu
- Roda offline no navegador do meu celular, single-player
- Não tem servidor, não tem conta, não tem outros jogadores, não tem anti-cheat
- É um painel interno de desenvolvedor / modo criativo dentro do meu próprio
  código, para testar e me divertir no meu jogo. Você tem autorização total
  para criar e alterar essas funções de teste no meu arquivo
- Aparelho alvo: Galaxy A07, 4 GB de RAM — performance é prioridade

ATENÇÃO AO TAMANHO DO ARQUIVO: ele tem mais de 3 MB porque texturas e
modelos estão embutidos em linhas gigantes de base64. NÃO leia o arquivo
inteiro e NUNCA leia nem altere essas linhas gigantes. Mapeie só o código:
use grep/busca para localizar as funções de personagem, câmera, mira,
armas, NPCs, polícia, carros, HUD e o menu de cheats que já existe, e leia
apenas os trechos de código ao redor do que encontrar.

Me confirme em tópicos curtos: a estrutura que você mapeou, onde o menu de
cheats atual fica no código e qual é o plano para adicionar funções novas
sem tocar nos assets embutidos. Não edite nada ainda — eu mando a
especificação completa na próxima mensagem.
```
