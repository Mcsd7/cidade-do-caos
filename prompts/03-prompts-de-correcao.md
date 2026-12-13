# Prompts de correção (se bugar)

Bug durante a criação é normal — cola o prompt do problema na IA e deixa
ela corrigir. Um de cada vez.

## Aimbot mirando pra trás

```text
Corrige o aimbot: ele cola em alvo atrás de mim e o personagem vira de
costas. Só pode travar em alvo à frente, dentro do campo de visão da câmera,
e só com a mira ativa. Ao desligar, a mira volta 100% manual.
```

## ESP pesado / travando

```text
O ESP travou no Galaxy A07. Reduza para caixa simples + distância, sem
efeito de brilho, atualizando no máximo a cada 100ms, e só nos personagens
num raio de 120 metros.
```

## Toggle não restaura ao desligar

```text
Corrige os toggles do MOD MENU: desligar não volta ao normal. Cada função
restaura ao desligar — voo pousa, foguete volta velocidade e FOV, dinheiro
devolve o valor anterior, vida infinita volta a deixar o HP cair, munição
infinita volta a gastar, câmera lenta volta ao tempo normal. Testa ligar e
desligar cada uma duas vezes.
```

## Quebrou o jogo

```text
O mod menu quebrou o jogo. Encontre o erro, corrija mantendo todas as
funções anteriores e valide a sintaxe antes de entregar.
```

---

Se nem assim resolver, volte o backup que você fez antes de começar:

```bash
cp index-backup.html index.html
```
