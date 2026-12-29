---
name: simulacao-xadrez
license: CC-BY-NC-4.0 (uso comercial proibido)
description: Simula vários futuros de uma decisão como um tabuleiro de xadrez — ramifica caminhos com o outro lado respondendo, poda ramos inviáveis, aplica veto do rei, compara em faixas honestas (Minimax/Expectimax + menor arrependimento) e escolhe a melhor jogada. Use quando o usuário pedir simulação de cenários, melhor estratégia, "e se" ou decisão com várias opções.
---

# Simulação Xadrez — algoritmo de decisão em faixas

Um protocolo só. Sem camadas v1/v2 brigando: regra nova substitui a velha.

## Passo zero — triagem (proporcionalidade)
Classifique a decisão **antes** de simular:
- **Modo Rápido (porta de mão dupla — reversível e barata):** 3 jogadas, 1 lance de resposta, ou decidir direto com ~70% da informação e corrigir no caminho. Esperar 90% é lentidão disfarçada de rigor.
- **Modo Completo (cara ou irreversível):** algoritmo completo abaixo.

## Algoritmo (execução em ordem)

### 1. Tabuleiro em fatos
Registre em bullets curtos:
- **Peças (recursos)** e **relógio** (prazo real da decisão).
- **Rei** (o que não pode cair de jeito nenhum).
- **Terreno** (quem o ambiente favorece) e **trade-off** (objetivos secundários em conflito).
- **Centro de gravidade** dos dois lados (a força que, se cair, derruba o resto).

### 2. Buracos antes do chute
Liste variáveis desconhecidas.
- Se uma variável **sozinha vira o veredito** e dá pra perguntar/testar barato → **pergunte/teste antes de ranquear**.
- Simular com buraco preenchido de chute é proibido sem declarar `[HIPÓTESE]` ou `[CHUTE]`.

### 3. Outro lado com objetivo
Defina o que o outro lado (ou mercado/acaso) **quer, teme, espera que eu faça e o que o faz quebrar**.
- Com fonte real (histórico, preço, comportamento) ou marcado `[HIPÓTESE]` — adversário sem fonte é boneco, não jogador.
- Procure cooperação escondida / ganho mútuo antes de assumir soma zero.

### 4. Jogadas candidatas (3–6 movimentos)
Gere por intuição e depois julgue pela busca:
- Sempre incluir **1 nicho pequeno dominável** (posição onde dá pra vencer primeiro; 0,1% de mercado gigante não é posição).
- Sempre incluir **1 jogada indireta** (desequilibrar posição/expectativa antes do confronto) ou sem confronto, se existir.
- **Declare a jogada favorita e ataque ela primeiro.**

### 5. Busca em árvore (Minimax / Expectimax com poda)
Para cada jogada candidata:
1. **Expansão:** ramifique nas respostas plausíveis do outro lado (não molde fixo de 3).
   - Se há **adversário estratégico** → avalie pelo **pior caso realista (Minimax)**.
   - Se há **acaso/mercado** → pondere faixas largas **(Expectimax qualitativo)**.
2. **Poda:** corte ramos impossíveis/absurdos declarando em 1 linha: `[PODA: motivo]`.
3. **Alocação (explorar × explotar):** aprofunde mais nos ramos promissores e nos pouco testados com potencial.
4. **Critério de parada:** pare de ramificar quando o lance seguinte não altera a ordem do topo (declare esse critério).
5. **Fricção real:** plano no papel degrada na prática — inclua margem/reserva e o ponto culminante após o qual insistir enfraquece.

### 6. Avaliação por faixas (sem número mágico)
Separe as 5 dimensões: **Rei protegido · Custo · Pior caso · Reversibilidade · Assimetria (barbell: núcleo seguro + aposta pequena de teto alto)**.
- **Veto do Rei:** se uma jogada expõe o Rei à queda fácil → rebaixar/eliminar automaticamente.
- **Comparação:** use faixa larga (`ex.: 70–85`) apenas com base pesquisável; **sem base, use só ordem qualitativa** (`melhor`, `empate`, `pior`), nunca número inventado.
- **Taxa base primeiro:** parta da frequência da classe de referência ampla antes de ajustar pelos detalhes deste caso.
- **Regra de empate e desempate:** se duas faixas se sobrepõem (diferença menor que a largura), declare **EMPATE**. Para desempatar empate prático, prefira a opção de **maior reversibilidade** e **menor arrependimento no pior caso (Minimax Regret)**.

### 7. Sensibilidade, condição de virada e atualização
- Nomeie **qual variável inverte o ranking** e o **sinal observável** que manda trocar a linha no meio do jogo. Sem sinal observável, a condição é enfeite.
- **Ciclo de atualização por evidência:**
  - Sinal fraco → mantém a faixa.
  - Sinal médio → desloca apenas o limite afetado em passo pequeno.
  - Sinal decisivo → reabre a árvore e reranqueia.

### 8. Pré-mortem e pré-compromisso
No **relógio real da decisão** (segundos, dias ou meses):
- **Pré-mortem:** imagine a jogada falhando e liste a causa mais provável para desenhá-la para fora do plano.
- **Caminho inverso:** imagine que deu certo e liste as **3 condições** que tiveram que ser verdade.
- **Pré-compromisso:** se a emoção puder renegociar o plano, escreva antes a regra de troca de linha.

### 9. Veredito com núcleo de estratégia
- **Diagnóstico (2–3 frases):** nomeie o obstáculo real (meta não é estratégia).
- **Política-guia (1 frase):** o que você **proíbe** fazer (trade-off explícito).
- **Ações coerentes:** que se reforçam como sistema (não lista solta).
- **Jogada escolhida + métrica + prazo + condição de encerrar/trocar.**

## Registro e placar (`previsoes.md`)
Toda simulação de decisão **real** (nunca hipotética/teste) adiciona uma linha:
`| Data | Decisão | Jogada | Métrica e Prazo | Faixa | Rótulo (fato/hipótese/chute) | Resultado | Lição (qualidade × sorte) |`

- No passo zero da próxima simulação real, confira previsões vencidas (se pendentes, declare como dívida sem travar).
- Separe **qualidade da decisão** de **sorte** e **informação escondida**.
- Enquanto o placar for `0/0`, não declare melhora provada — apenas hipótese.

## Formato padrão de entrega (curto)
1. **Modo** (`Rápido` ou `Completo`) + **Tabuleiro em fatos**
2. **Ranking em faixas** (ou ordem qualitativa se sem base) + **Veto/Empate**
3. **Veredito** (diagnóstico, política-guia, jogada escolhida)
4. **Condição de virada** (sinal observável + métrica/prazo)

Árvore completa apenas se o usuário pedir ou se a decisão for irreversível. Nunca inventar venda, depoimento, estatística ou base — sem prova, escreva `"sem prova"`.
