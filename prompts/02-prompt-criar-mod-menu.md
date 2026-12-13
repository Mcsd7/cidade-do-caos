# Prompt 2 — Criar o MOD MENU completo (colar depois da confirmação do Prompt 1)

```text
Agora crie o MOD MENU completo no mesmo index.html, sem remover nenhuma
função atual e sem inverter controles.

INTERFACE
- Botão flutuante circular com ícone de raio ⚡ no topo da tela, arrastável,
  abre e fecha o painel sem cobrir o mapa nem os botões de mirar/atirar
- Painel escuro translúcido com blur, bordas arredondadas
- Cabeçalho "MOD MENU" em verde neon
- Abas: COMBATE | JOGADOR | VEÍCULO | MUNDO
- Cada função com interruptor liga/desliga animado; sliders com valor visível
- Botões grandes para toque; fechado, não cobre nenhum controle

FUNÇÕES — COMBATE (as mais importantes, faça primeiro)
- AIMBOT: com a mira ativa, ela cola suavemente no NPC/policial mais próximo
  À FRENTE do personagem (nunca atrás), acompanha o alvo se mexendo e solta
  ao desligar ou ao alvo cair. Slider de força da cola
- ESP: destaca NPCs e policiais através de paredes com contorno/caixa
  colorida, nome e distância em metros. Só personagens do meu jogo
- NO RECOIL: tiro sem recuo e sem dispersão enquanto ligado
- INFINITE AMMO: munição nunca acaba e não precisa recarregar
- VIDA INFINITA: HP não cai enquanto ligado; ao desligar, volta ao normal

FUNÇÕES — JOGADOR
- VOAR com slider de altura (joystick move no ar, pouso suave ao desligar)
- VELOCIDADE slider 1x–5x
- PULO GIGANTE

FUNÇÕES — VEÍCULO
- CARRO FOGUETE: chama no escapamento, aceleração muito além do normal,
  velocímetro passa de 300 km/h; ao desligar volta ao normal
- SPAWNAR SUPERCARRO na frente do personagem, já dirigível, sem nascer
  dentro de parede/prédio
- VEÍCULO INDESTRUTÍVEL

FUNÇÕES — MUNDO
- DINHEIRO INFINITO (ao desligar, restaura o valor anterior)
- POLÍCIA SOME: zera o procurado e remove viaturas E policiais a pé
- CÂMERA LENTA: mundo lento, personagem em velocidade normal
- DIA/NOITE: alterna na hora

REGRAS DE ENTREGA
1. Tudo no mesmo index.html, nenhuma dependência nova, funciona offline
2. Cada função liga e desliga de verdade, restaurando o comportamento original
3. Leve para celular de 4 GB: sem partículas pesadas nem luzes novas
4. Valide a sintaxe antes de entregar
5. Ao terminar, resumo em português: o que foi criado, onde testar cada
   função e qualquer limitação encontrada
```

## Depois que ela terminar, teste nesta ordem

1. ESP ligado: personagens destacados através da parede
2. AIMBOT: mira cola no alvo à frente e acompanha ele se mexendo
3. INFINITE AMMO + NO RECOIL: atirando sem parar, mira firme
4. VIDA INFINITA
5. VOAR → CARRO FOGUETE → SPAWNAR SUPERCARRO
6. DINHEIRO INFINITO, POLÍCIA SOME, CÂMERA LENTA, DIA/NOITE

Bugou alguma coisa? Vai para os [Prompts de correção](03-prompts-de-correcao.md).
