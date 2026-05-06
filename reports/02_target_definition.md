# 2. Definição da Target

> Segunda fase do CRISP-DM aplicada ao caso Tech Challenge Fase 1. Foco conforme briefing do desafio: **entendimento conceitual** sobre a variável-alvo, não formulação técnica de modelo.

---

## 2.1 Variável que representa a satisfação do cliente

A variável-alvo do problema é o `nps_score`, presente na base disponibilizada para o desafio. O dicionário de dados a define como "Nota de satisfação do cliente (NPS), variando de 0 a 10, coletada após a experiência de compra".

Há uma particularidade da variável que vale registrar desde já. A escala de uma pesquisa de NPS, por desenho original do método, é inteira de 0 a 10, e cada respondente escolhe um único número inteiro nesse intervalo. Na base do desafio, no entanto, o `nps_score` aparece como variável contínua com casas decimais, fora do padrão de uma resposta direta de pesquisa. A natureza exata dessa configuração será investigada na EDA, mas ela não introduz entrave metodológico imediato. Caso a estratégia de modelagem demande, é viável arredondar a variável para a escala inteira de 0 a 10, equivalente ao formato original de uma pesquisa de NPS, como etapa de preparação dos dados, sem perda relevante para os fins do trabalho.

A escolha do `nps_score` como target operacionaliza, no plano dos dados, o indicador discutido em todo o Bloco 1, o Net Promoter Score como medida de encantamento e como preditor das alavancas de crescimento de recompra, boca a boca e participação de mercado.

---

## 2.2 Justificativa da escolha

A escolha do `nps_score` como variável-alvo se sustenta em duas frentes complementares, uma conceitual e outra prática.

No plano conceitual, o argumento foi desenvolvido ao longo do Bloco 1. O NPS foi identificado como o indicador focal do problema por mensurar encantamento, e não apenas satisfação, e por estar diretamente conectado às três alavancas estruturais de crescimento em e-commerce, que são recompra, boca a boca e participação de mercado. Trata-se também do indicador padrão de fidelidade e propensão a recomendar utilizado por empresas do setor. Definir o `nps_score` como target mantém continuidade direta entre o problema diagnosticado no Bloco 1 e a que será o centro da análise diagnóstica.

No plano prático, o `nps_score` é a única variável presente na base que representa, de forma direta, a percepção declarada do cliente sobre sua experiência do objeto estudado. Existe a variável `csat_internal_score` que, muito embora, seja uma métrica de satisfação, não se pode precisar se ela está atribuída ao histórico do cliente ou à experiência do seu pedido correspondente. As demais variáveis capturam características operacionais e de comportamento (perfil do cliente, atributos do pedido, performance logística, atendimento, recompra, reclamações) que servem como variáveis explicativas, mas não substituem a variável-resposta. Para a identificação dos fatores que explicam o NPS a partir dessas variáveis, o `nps_score` se torna a escolha natural e única razoável dentro da base disponibilizada.

---

## 2.3 Momento de coleta na jornada

Conforme o dicionário de dados do desafio, o `nps_score` é coletado "após a experiência de compra". Essa colocação na jornada tem três implicações para o trabalho.

A primeira é que a pesquisa captura a experiência completa do cliente, do checkout até o pós-venda. Isso fica visível na própria estrutura da base, em que features de etapas posteriores ao ato de compra já estão preenchidas no momento em que o NPS é registrado, incluindo dados de logística (tempo de entrega, atrasos, tentativas), de atendimento (contatos com SAC, tempo de resolução, reclamações) e de comportamento subsequente (recompra em até 30 dias). Em outras palavras, o NPS observado na base não reflete apenas o ato de compra em si, mas o conjunto da relação ao longo de toda a jornada de compra.

A segunda implicação é a existência de uma janela temporal entre o evento de compra e o momento da coleta da pesquisa, durante a qual o cliente vivencia diferentes etapas da jornada (entrega, atendimento, eventual recompra) que vão compor a experiência avaliada. A presença de uma feature como `repeat_purchase_30d` indica que essa janela cobre, no mínimo, os 30 dias subsequentes ao pedido. 

A terceira implicação retoma o argumento central do Bloco 1. O NPS é, por construção, um indicador posterior ao evento que avalia. Quando a nota chega, a experiência já aconteceu e seu impacto na percepção do cliente já está incorporado à relação. A oportunidade que motiva este trabalho é acompreender os determinantes dessa nota a partir de dados de momentos anteriores da jornada, permitindo à empresa atuar durante o ciclo da experiência, e não apenas após seu encerramento.

---

## 2.4 Riscos de uso inadequado da variável

O uso da `nps_score` como variável-alvo para o EDA, ou até mesmo para um modelo preditivo, envolve quatro frentes de risco que merecem atenção. Duas decorrem do desenho do dataset, e duas decorrem da arquitetura do problema preditivo e de seus desdobramentos.

1. **Vazamento de dados por features pós-evento.** Como discutido em 2.3, a coleta do NPS acontece depois da experiência completa, e a base traz, em cada linha, dados de etapas posteriores ao pedido. Esse desenho configura risco de vazamento se features capturadas em momento simultâneo ou posterior à formação do NPS forem usadas como preditoras de um modelo que se pretende aplicar antes da pesquisa. As variáveis mais sensíveis nesse aspecto são `csat_internal_score` (indicador interno de satisfação, conceitualmente próximo ao próprio NPS), `complaints_count` (número de reclamações registradas), `customer_service_contacts` e `resolution_time_days` (atrito tardio na jornada) e `repeat_purchase_30d` (comportamento subsequente em janela de 30 dias após o pedido). A mitigação desse risco deve ser tratada na fase de Data Preparation, e a decisão de incluir ou excluir cada uma dessas features dependerá da janela temporal em que o modelo for aplicado.

2. **Particularidades de escala e distribuição na base.** Como apontado em 2.1, o `nps_score` aparece em escala contínua de 0.0 a 10.0, fora do padrão de uma resposta direta de pesquisa. Esse formato não compromete a modelagem em si, mas exige cuidado interpretativo. Qualquer benchmark externo ou comparação com NPS reportado por outras empresas só faz sentido após ajuste para a escala inteira de 0 a 10. Da mesma forma, definições de classe (por exemplo, promotor com nota igual ou superior a 9) precisam ser feitas sobre a versão arredondada da variável, sob pena de gerar critérios não-comparáveis com a literatura.

3. **Snapshot transversal único da base.** A base é cross-sectional, sem marcador temporal, com uma única observação por cliente e sem séries históricas. Isso impõe duas limitações para o trabalho. Não é possível validar o modelo em diferentes janelas de tempo, o que reduz a confiança em sua estabilidade quando aplicado ao longo dos meses. Também não é possível incorporar efeitos sazonais, de tendência ou de comportamento longitudinal do cliente, o que limita a riqueza de features potenciais. Essas limitações são próprias do dataset, e a consequência prática é que modelos e conclusões derivados deste trabalho devem ser entendidos como estáticos, válidos para o snapshot disponível e sujeitos a drift quando aplicados em produção.

4. **Uso indevido das leituras interpretativas do modelo.** Um eventual modelo preditivo de NPS gera, além das previsões, um subproduto interpretativo central para o valor do trabalho. Trata-se da leitura sobre quais variáveis pesam mais para puxar a nota do cliente para cima ou para baixo, e é justamente o que permite à empresa identificar dores prioritárias e direcionar ações de melhoria. O mesmo insight, contudo, pode ser instrumentalizado em sentido oposto. Se a área que opera a pesquisa de NPS tiver acesso à interpretabilidade do modelo, há risco de a seleção amostral ser orientada por features favoráveis em vez de seguir critério aleatório ou estratificado e cego. Em vez de a empresa atuar sobre as dores reveladas pelo modelo, pode passar a sobrerrepresentar na pesquisa cohorts em que as features já se encontram em patamar favorável, gerando NPS reportado mais alto sem qualquer melhoria de processo subjacente. A mitigação é organizacional, e passa pela separação estrita entre o time que desenvolve e interpreta o modelo do time que opera a pesquisa, com a coleta mantida cega aos insights interpretativos extraídos do modelo.

---

## 2.5 Síntese das perguntas-chave do Bloco 2

| Pergunta | Resposta síntese |
|---|---|
| Qual variável representa a satisfação do cliente? | O `nps_score`, definido no dicionário do desafio como nota de NPS de 0 a 10 coletada após a experiência de compra. Aparece na base em escala contínua de 0.0 a 10.0, fora do padrão original de uma pesquisa de NPS, podendo ser arredondado à escala inteira na fase de preparação dos dados conforme a estratégia de modelagem demande. |
| Por que essa variável foi escolhida? | Por dois motivos complementares. No plano conceitual, retoma o argumento do Bloco 1, em que o NPS foi identificado como o indicador focal do problema, conectado às alavancas de recompra, boca a boca e participação de mercado. No plano prático, é a única variável da base que representa, de forma direta, a percepção declarada do cliente sobre sua experiência. |
| Em que momento da jornada a informação é coletada? | Após a experiência de compra, conforme o dicionário do desafio. A pesquisa captura a jornada completa, do checkout ao pós-venda, e a presença da feature `repeat_purchase_30d` indica que a janela cobre, no mínimo, os 30 dias subsequentes ao pedido. Como o NPS se forma depois do evento avaliado, o trabalho propõe mapear os influenciadores dessa nota a partir de dados disponíveis em momentos anteriores da jornada. |
| Existe algum risco de usar essa variável de forma inadequada? | Sim, em quatro frentes seja para EDA ou eventual modelagem. (1) Vazamento de dados por uso de features também coletadas após o evento, como `csat_internal_score`, `complaints_count` e `repeat_purchase_30d`. (2) Particularidades da escala contínua e da distribuição observada na base, que exigem cuidado interpretativo e ajuste para benchmarks externos. (3) Limitações por a base ser snapshot transversal sem marcador temporal, o que impede validação multi-período e expõe modelos a drift quando aplicados em produção. (4) Uso indevido das leituras interpretativas do modelo, que podem ser instrumentalizadas para gaming via seleção amostral, exigindo separação organizacional entre o time que desenvolve o modelo e o time que opera a pesquisa. |
