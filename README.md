# Cidade do Caos — Mundo Aberto 3D

Jogo de mundo aberto 3D estilo GTA criado **100% com IA, direto do celular**,
sem PC — e agora com **MOD MENU completo** criado do mesmo jeito: só pedindo
para a IA.

Feito no canal [Offensive Technology](https://www.youtube.com/@offensivetechnology7).

- 🎬 Vídeo da criação do jogo: [Mandei a IA Recriar o GTA no Meu Celular Fraco… e Ela Fez](https://www.youtube.com/watch?v=wzQLJqzb8Oo)
- ⚡ Vídeo dos cheats: [Como Criar Qualquer Cheat com IA do Zero no Celular Fraco (Passo a Passo)](https://www.youtube.com/watch?v=khsSRJMqfH0)
- 📝 Prompts usados: pasta [`prompts/`](prompts/) — copiar, colar e criar o seu

## Como jogar

Baixe o `index.html` e abra no **Chrome do celular** (ou em qualquer
navegador moderno, no celular ou no PC). É um arquivo único e **roda
offline**, sem instalar nada e sem internet.

Também dá pra rodar local no Termux:

```bash
python3 -m http.server 8000
```

Depois abra `http://127.0.0.1:8000` no navegador.

Na tela inicial, escolha **Turbo Mobile** se o seu celular for fraco
(4 GB de RAM) e toque em **JOGAR**.

## Como abrir o MOD MENU

Toque no botão **⚡** na tela (ou aperte **M** no teclado). O painel abre
com 4 abas:

### 🎯 COMBATE
- **Aimbot** — com a mira ativa, ela cola no personagem mais próximo **à frente** (nunca atrás)
- **ESP** — caixa + nome + distância dos personagens, visível através de paredes
- **No Recoil** — tiro sem recuo e sem dispersão
- **Infinite Ammo** — munição nunca acaba
- **Vida Infinita** — HP não cai enquanto ligado

### 🏃 JOGADOR
- **Voar** — segure CORRER para subir
- **Velocidade** — slider de 1x a 5x
- **Pulo Gigante**

### 🚗 VEÍCULO
- **Carro Foguete** — aceleração absurda, com chama no escapamento
- **Spawnar Supercarro** — aparece na sua frente, já dirigível
- **Indestrutível** — o carro não quebra

### 🌍 MUNDO
- **Dinheiro Infinito** — ao desligar, o valor anterior volta
- **Polícia Some** — zera o procurado e afasta viaturas e policiais
- **Câmera Lenta** — mundo lento, você em velocidade normal
- **Dia / Noite** e **Ir pro Sítio**

Cada função liga e desliga de verdade, restaurando o comportamento
original do jogo.

## O que tem no jogo

- Cidade 3D em terceira pessoa, otimizada pra celular fraco (4 GB de RAM)
- Personagem realista que anda, corre, pula, mira e atira
- 6 carros dirigíveis (sedan, pickup, esportivo, SUV, viatura e lowrider) e trânsito
- Polícia, nível de procurado, missões, dinheiro e minimapa
- Lojas exploráveis, rodovia, posto, lago e o Sítio do Caos
- Modo noite

## Como foi criado

O jogo foi gerado com IA rodando no Termux, num Samsung Galaxy A07.
O MOD MENU foi criado com os prompts da pasta [`prompts/`](prompts/):
contexto claro + especificação detalhada + regras de entrega. O passo a
passo completo está no vídeo dos cheats acima.

> ⚠️ **Tutorial educacional.** Os cheats são um painel interno de
> desenvolvedor dentro do **meu próprio jogo**, offline e single-player.
> Não é injeção, não é root e não é cheat para jogo de terceiros — é a IA
> alterando o meu próprio código, e é esse método que o vídeo ensina.
>
> Jogo estilo GTA feito por fã para estudo. Não é um produto oficial da
> Rockstar Games.
