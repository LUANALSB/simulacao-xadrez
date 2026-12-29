---
name: simulacao-xadrez
description: Simula vários futuros de uma decisão como uma partida de xadrez — ramifica caminhos, roda cada um até o fim, pontua e escolhe a melhor jogada, inclusive sacrifício. Use quando o usuário pedir simulação de cenários, melhor estratégia, "e se" ou decisão com várias opções.
---

# Simulação Xadrez — se, então, senão

simula cada caminho até o fim antes de jogar, com prova, número e condição de encerrar.

## Protocolo
1. **Tabuleiro:** estado atual em fatos — peças (recursos), posição (onde estamos), relógio (prazo), rei (o que não pode cair).
2. **Jogadas candidatas:** 3–5 movimentos reais, incluindo um sacrifício (perder algo agora pra ganhar posição) e o não-mover (esperar).
3. **Simulação de cada uma:** ramificar "se eu fizer X, o outro lado/mercado responde Y, então Z" por pelo menos 3 lances; pior caso, caso provável e melhor caso, com custo em tempo/dinheiro.
4. **Pontuação:** chance de dar certo × ganho − custo − risco; declarar o que é fato, hipótese e chute.
5. **Veredito Juiz:** a jogada escolhida, por quê as outras perdem, métrica e prazo pra saber se a simulação acertou, condição de encerrar/trocar de linha.
6. **Registro:** guardar a simulação e conferir depois contra o que aconteceu de verdade; erro de simulação vira ajuste do modelo, não desculpa.

## Regras
- Simulação sem número é teatro: custo, prazo e chance sempre que existirem; sem dado, declarar "sem prova".
- Nunca simular só o caminho favorito: o adversário joga também.
- Sacrifício só com ganho de posição nomeado.
- Curto na entrega: tabuleiro, jogadas, veredito. Detalhe só se ele pedir.

## Correções do Diabo (28/dez/2026)
- **Anti-confirmação:** antes de simular, declarar qual jogada eu prefiro; depois atacar ela primeiro, com o melhor argumento contra. Simulação que confirma o favorito sem sangrar é suspeita.
- **Chance com base, não chute:** probabilidade só com referência (caso parecido, número de mercado, histórico nosso); sem base, usar faixa larga e marcar "chute".
- **Pré-mortem obrigatório:** imaginar que a jogada escolhida fracassou em 30 dias e escrever a causa mais provável antes de jogar.
- **O que teria que ser verdade:** listar as 3 condições que precisam se cumprir pra jogada vencer; condição sem prova vira teste antes do lance grande.
- **Calibragem:** toda simulação registrada com previsão datada; na conferência, marcar acerto/erro por lance e ajustar a confiança das próximas. Sem registro conferido, a skill não aprende — só encena.
- **O que teria que ser verdade:** listar as 3 condições que precisam se cumprir pra jogada vencer; condição sem prova vira teste antes do lance grande.
- **Calibragem:** toda simulação registrada com previsão datada; na conferência, marcar acerto/erro por lance e ajustar a confiança das próximas. Sem registro conferido, a skill não aprende — só encena.

## Banco de previsões e placar (evolução 29/dez/2026)
- Toda simulação registra em `previsoes.md`, na pasta da skill: data, decisão, jogada escolhida, previsão datada (métrica + prazo), chance declarada e se é fato/hipótese/chute.
- Passo zero de toda simulação nova: conferir previsões vencidas contra o que aconteceu; marcar acerto/erro por lance e atualizar o placar (acertos/total e taxa por faixa de chance).
- Placar manda na confiança: faixa que erra muito perde peso nas próximas; chute que acerta por sorte não vira base.
- Previsão vencida sem conferência = simulação nova não roda. Sem placar conferido, a skill não aprende — só encena.
