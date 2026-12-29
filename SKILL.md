---
name: simulacao-xadrez
license: CC-BY-NC-4.0 (uso comercial proibido)
description: Simula vários futuros de uma decisão como um tabuleiro de xadrez — ramifica caminhos com o outro lado respondendo, pontua em faixas honestas e escolhe a melhor jogada. Use quando o usuário pedir simulação de cenários, melhor estratégia, "e se" ou decisão com várias opções.
---

# Simulação Xadrez — se, então, senão

Um protocolo só. Sem camadas v1/v2 brigando: regra nova substitui a velha, não empilha em cima.

## Passo zero — proporcionalidade
Antes de simular, classificar a decisão:
- **Reversível e barata:** simulação curta (3 jogadas, 1 lance de resposta) ou nem simular — testar de verdade ensina mais. Triagem: gastar esforço onde ele paga; pergunta fácil demais ou impossível demais não ganha simulação completa.
- **Cara ou irreversível:** simulação completa abaixo.
Simular custa tempo e token; ritual maior que o risco é erro, não rigor.

## Protocolo
1. **Tabuleiro em fatos:** peças (recursos), posição e terreno (quem o ambiente favorece), relógio (prazo real da decisão), rei (o que não pode cair), objetivos secundários em conflito e o centro de gravidade dos dois lados — a fonte de força que, se cair, derruba o resto. Declarar o trade-off; decisão real quase nunca tem um objetivo só.
2. **Buraco antes do chute:** listar as variáveis desconhecidas. Se uma variável sozinha pode virar o veredito e dá pra perguntar/testar barato, perguntar/testar antes de simular — pergunta que vira o veredito se faz antes do ranking, não vira botão de card depois. Simular com buraco preenchido de chute é proibido sem declarar.
3. **Outro lado com objetivo:** o que ele quer, o que teme, o que o faz quebrar e o que ele espera que eu faça — a melhor jogada dele depende da expectativa dele sobre mim. Com fonte — o que ele fez antes, quanto cobra, onde ganha — ou marcado como hipótese; adversário inventado joga do jeito que eu quero, e sem fonte ele é boneco, não jogador. Se não há adversário (mercado, acaso), dizer quem responde e como. Quase todo conflito real tem parte de cooperação escondida: procurar o ganho mútuo e a saída com dignidade antes de assumir soma zero.
4. **Jogadas candidatas:** 3–6 movimentos reais, gerados por intuição e depois verificados pela busca — intuição propõe, simulação julga. Incluir sempre uma jogada indireta (não bater de frente na força dele; desequilibrar posição, expectativa ou vontade antes do confronto) e uma que resolve sem confronto, quando existirem. Sacrifício e não-mover só quando fazem sentido, não por ritual. Declarar a favorita e atacar ela primeiro.
5. **Árvore com peso:** cada jogada ramifica nas respostas prováveis do outro lado (não um molde fixo de 3), cada ramo com peso em faixa larga e rótulo fato/hipótese/chute. Árvore sem peso é lista maior; contar futuros não é prova de nada. Podar ramo impossível declarando o corte. Revisitar mais os ramos promissores e os pouco testados com potencial (explorar × explotar), em vez de gastar igual em todos. Parar de ramificar quando o lance seguinte não muda o ranking — declarar esse critério de parada. Assumir fricção: plano no papel degrada no real, então margem e reserva fazem parte da jogada, e existe um ponto culminante depois do qual insistir só enfraquece.
6. **Nota em faixa, decomposta:** rei protegido, custo, pior caso e reversibilidade separados, sempre em faixa (ex.: 70–85), nunca ponto exato sem base. Diferença menor que a largura da faixa é empate — dizer empate, não inventar vencedor. Probabilidade só com referência; sem base pesquisável, nada de faixa numérica — só ordem qualitativa (melhor, pior, empate), porque número inventado ancora a cabeça mesmo com rótulo de chute. Começar pela taxa base da classe de referência mais ampla defensável — com que frequência isso acontece em casos parecidos — e só depois ajustar pelos detalhes deste caso, com evidência; classe estreita e lisonjeira é armadilha, e detalhe vívido sem taxa base infla a estimativa. Listar as forças em conflito dos dois lados antes de fechar a faixa.
7. **Sensibilidade, condição de virada e ciclo de atualização:** qual variável inverte o ranking e qual sinal observável, no meio do jogo, manda trocar a linha. Sem sinal observável, a condição é enfeite. Simulação não é foto, é ciclo: a cada fato novo, reobservar, reorientar e atualizar a faixa em passo pequeno — salto grande só com sinal realmente decisivo. Quem atualiza o ciclo mais rápido que o outro lado joga dentro da decisão dele.
8. **Pré-mortem no relógio da decisão:** imaginar a jogada escolhida fracassando no prazo dela (segundos, dias ou meses — o prazo real, nunca um número fixo) e escrever a causa mais provável antes de jogar. Fazer também o caminho inverso: imaginar que já deu certo e voltar passo a passo — o que teve que acontecer. Listar as 3 condições que teriam que ser verdade pra ela vencer. Quando a emoção do momento puder renegociar o plano, pré-comprometer a regra de troca de linha antes, por escrito.
9. **Veredito com núcleo de estratégia:** diagnóstico em 2–3 frases nomeando o obstáculo real (meta não é estratégia; palavra bonita sem obstáculo é enfeite), política-guia em 1 frase que proíbe opções tentadoras, e ações coerentes que se reforçam — projeto solto que só coexiste não conta. Mais: jogada escolhida, por que as outras perdem ou empatam, métrica e prazo pra saber se a simulação acertou, condição de encerrar/trocar a linha.

## Registro e placar
- Toda simulação de decisão real registra em `previsoes.md`: data, decisão, jogada escolhida, previsão datada (métrica + prazo), faixa declarada e rótulo fato/hipótese/chute. Simulação hipotética/de teste não entra no placar.
- Conferir previsões vencidas no passo zero da próxima simulação real e atualizar o placar (acertos/total e taxa por faixa). Previsão vencida sem conferência vira dívida declarada na entrega — não trava a simulação, porque regra que trava tudo é regra que será ignorada.
- Julgar o processo, não só o resultado: decisão boa pode dar errado por azar e decisão ruim pode dar certo por sorte; na conferência, separar qualidade da decisão, sorte e informação escondida, senão o placar ensina a lição errada.
- Placar manda na confiança: faixa que erra muito alarga nas próximas; chute que acerta por sorte não vira base. Enquanto o placar estiver 0/0, nenhuma "evolução" da skill pode ser declarada como melhora provada — só como hipótese.

## Entrega
- Curta por padrão: tabuleiro, ranking em faixas, veredito, condição de virada. Árvore completa só se ele pedir ou se a decisão for irreversível.
- Se ele pedir pra ver rodando: card interativo com as variáveis que ele pode ligar/desligar e o ranking virando — mostrando as faixas, não nota exata.
- Imagem ilustrativa só depois do veredito e nunca como prova: ilustração ajuda a enxergar o cenário, mas imagem bonita junto do ranking vende a estratégia antes de ela ser testada.
- Nunca inventar venda, depoimento, estatística ou base que não existe. Sem prova, escrever "sem prova".
