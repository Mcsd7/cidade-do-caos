# Prompts usados no vídeo — Como Criar Qualquer Cheat com IA

Estes são os prompts do vídeo
[Como Criar Qualquer Cheat com IA do Zero no Celular Fraco (Passo a Passo)](https://www.youtube.com/watch?v=khsSRJMqfH0),
separados e prontos para copiar e colar na sua IA de programação
(Codex, Claude Code, Antigravity ou similar), direto no celular pelo Termux.

> ⚠️ **Uso educacional, no seu próprio jogo.** Os cheats aqui são um painel
> interno de desenvolvedor dentro do código do **seu** jogo, offline e
> single-player. Não é injeção, não é root e não é cheat para jogo de
> terceiros.

## Ordem de uso

1. **Faça backup do seu jogo antes de tudo:**
   ```bash
   cp index.html index-backup.html
   ```
2. Cole o **[Prompt 1 — Mapear o jogo](01-prompt-mapear-o-jogo.md)** e espere a IA confirmar que entendeu a estrutura.
   - Se o seu `index.html` for grande (MBs, com texturas/modelos embutidos em base64), use a versão alternativa do mesmo arquivo: ela manda a IA mapear só o código com busca, sem ler as linhas gigantes de assets.
3. Cole o **[Prompt 2 — Criar o MOD MENU completo](02-prompt-criar-mod-menu.md)** e espere ela terminar.
4. Teste na ordem do desejo: **ESP → AIMBOT → munição infinita/sem recuo → vida infinita → voar → carro foguete → supercarro**.
5. Se algo bugar, use os **[Prompts de correção](03-prompts-de-correcao.md)** — um para cada problema comum.

## O que o Prompt 2 cria

- **COMBATE:** aimbot (só alvo à frente), ESP (caixa + nome + distância através da parede), no recoil, infinite ammo, vida infinita
- **JOGADOR:** voar, velocidade 1x–5x, pulo gigante
- **VEÍCULO:** carro foguete, spawnar supercarro, veículo indestrutível
- **MUNDO:** dinheiro infinito, polícia some, câmera lenta, dia/noite

Tudo no mesmo `index.html`, offline, leve para celular de 4 GB de RAM.

## Adapte para o seu jogo

Troque o caminho do arquivo e a descrição do projeto nos prompts pelo seu.
O método é o mesmo para qualquer função: **contexto claro + especificação
detalhada + regras de entrega**. É assim que você cria *qualquer* cheat —
ou qualquer função — só pedindo do jeito certo.

---

Feito no canal [Offensive Technology](https://www.youtube.com/@offensivetechnology7) —
IA grátis no celular, Termux e tutorial prático sem PC.
