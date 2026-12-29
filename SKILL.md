---
name: simulacao-xadrez
license: CC-BY-NC-4.0 (uso comercial proibido)
description: Simula vários futuros de uma decisão como um tabuleiro de xadrez — ramifica caminhos com o outro lado respondendo, pontua em faixas honestas e escolhe a melhor jogada. Use quando o usuário pedir simulação de cenários, melhor estratégia, "e se" ou decisão com várias opções.
---

# Simulação Xadrez — se, então, senão

Um protocolo só. Sem camadas v1/v2 brigando: regra nova substitui a velha, não empilha em cima.

## Passo zero — proporcionalidade
Antes de simular, classificar a decisão:
- **Reversível e barata:** simulação curta (3 jogadas, 1 lance de resposta) ou nem simular — testar de verdade ensina mais.
- **Cara ou irreversível:** simulação completa abaixo.
Simular custa tempo e token; ritual maior que o risco é erro, não rigor.

## Protocolo
1. **Tabuleiro em fatos:** peças (recursos), posição, relógio (prazo real da decisão), rei (o que não pode cair) e os objetivos secundários em conflito — decisão real quase nunca tem um objetivo só; declarar o trade-off.
2. **Buraco antes do chute:** listar as variáveis desconhecidas. Se uma variável sozinha pode virar o veredito e dá pra perguntar/testar barato, perguntar/testar antes de simular. Simular com buraco preenchido de chute é proibido sem declarar.
3. **Outro lado com objetivo:** o que ele quer, o que teme, o que o faz quebrar — com fonte ou marcado como hipótese. Sem isso ele é boneco, não jogador. Se não há adversário (mercado, acaso), dizer quem responde e como.
4. **Jogadas candidatas:** 3–6 movimentos reais. Sacrifício e não-mover entram só quando fazem sentido no tabuleiro — não por ritual. Declarar a jogada favorita antes de pontuar e atacar ela primeiro.
5. **Árvore com peso:** cada jogada ramifica nas respostas prováveis do outro lado (não um molde fixo de 3), cada ramo com peso em faixa larga e rótulo fato/hipótese/chute. Árvore sem peso é lista maior; contar futuros não é prova de nada. Podar ramo impossível declarando o corte. Parar de ramificar quando o lance seguinte não muda o ranking — declarar esse critério de parada.
6. **Nota em faixa, decomposta:** rei protegido, custo, pior caso e reversibilidade separados, sempre em faixa (ex.: 70–85), nunca ponto exato sem base. Diferença menor que a largura da faixa é empate — dizer empate, não inventar vencedor. Probabilidade só com referência; sem base, faixa larga marcada "chute".
7. **Sensibilidade e condição de virada:** qual variável inverte o ranking e qual sinal observável, no meio do jogo, manda trocar a linha. Sem sinal observável, a condição é enfeite.
8. **Pré-mortem no relógio da decisão:** imaginar a jogada escolhida fracassando no prazo dela (segundos, dias ou meses — o prazo real, nunca um número fixo) e escrever a causa mais provável antes de jogar. Listar as 3 condições que teriam que ser verdade pra ela vencer.
9. **Veredito:** jogada escolhida, por que as outras perdem ou empatam, métrica e prazo pra saber se a simulação acertou, condição de encerrar/trocar a linha.

## Registro e placar
- Toda simulação de decisão real registra em `previsoes.md`: data, decisão, jogada escolhida, previsão datada (métrica + prazo), faixa declarada e rótulo fato/hipótese/chute. Simulação hipotética/de teste não entra no placar.
- Conferir previsões vencidas no passo zero da próxima simulação real e atualizar o placar (acertos/total e taxa por faixa). Previsão vencida sem conferência vira dívida declarada na entrega — não trava a simulação, porque regra que trava tudo é regra que será ignorada.
- Placar manda na confiança: faixa que erra muito alarga nas próximas; chute que acerta por sorte não vira base. Enquanto o placar estiver 0/0, nenhuma "evolução" da skill pode ser declarada como melhora provada — só como hipótese.

## Entrega
- Curta por padrão: tabuleiro, ranking em faixas, veredito, condição de virada. Árvore completa só se ele pedir ou se a decisão for irreversível.
- Se ele pedir pra ver rodando: card interativo com as variáveis que ele pode ligar/desligar e o ranking virando — mostrando as faixas, não nota exata.
- Nunca inventar venda, depoimento, estatística ou base que não existe. Sem prova, escrever "sem prova".
