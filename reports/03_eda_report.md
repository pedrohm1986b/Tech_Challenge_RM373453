# 3. Análise Exploratória de Dados — Síntese Executiva

> Síntese dos achados do Bloco 3 do Tech Challenge. Este documento foi elaborado tendo como base os resultados obtidos no notebook `03_eda.ipynb`, em formato executivo, com curadoria de visualizações e tabelas. Audiência simulada: gerente de operações sem fluência estatística.
>
> Como o relatório se destina a decisores sem fluência técnica, alguns conceitos utilizados no notebook foram intencionalmente abstraídos. P-valor e magnitude, por exemplo, não aparecem no texto, ainda que tenham sido usados na análise do notebook para corroborar a seleção das principais alavancas, em conjunto com as correlações mais significativas. Para o detalhamento técnico, código, gráficos auxiliares e textos de leitura por seção, recomenda-se a consulta direta ao notebook.

---

## Sumário em 30 segundos

A base apresenta um cenário crítico de satisfação, com NPS agregado de **-74** e **80% dos clientes na faixa detratora**. A variação do NPS aparenta ser explicada quase inteiramente por dois grupos de fatores operacionais: atraso na entrega em relação ao prazo prometido e volume de reclamações pós-venda, com um terceiro fator complementar (tempo de resolução). Idade, tempo de relacionamento, região e perfil de compra praticamente não discriminam clientes satisfeitos de insatisfeitos. **O problema de satisfação parece ser horizontal e operacional, não segmentado por tipo de cliente.**

---

## 1. A base e o cenário operacional

A base contém 2.500 clientes, cada um com um pedido único, sem duplicidades nem valores faltantes. A inspeção descritiva traz três observações já preocupantes antes mesmo de cruzar variáveis com a target.

- A entrega chega no prazo prometido (zero ou um dia de atraso) em apenas **36% dos pedidos**. A média de atraso na base é de 2,2 dias.
- **99% dos clientes (2.477 de 2.500) registraram pelo menos uma reclamação**. A média entre reclamantes é de 4 reclamações.
- Apenas 9% dos clientes recompram em até 30 dias.

Em outras palavras, antes de olhar para as notas, a operação já apresenta alta fricção em duas frentes (entrega e pós-venda).

---

## 2. A target — NPS na base

A variável `nps_score` apresenta distribuição aproximadamente simétrica em torno de 4,4, sem o J-shape típico de uma base NPS (em que costumam aparecer dois picos, um nos detratores extremos e outro nos promotores). A simetria observada sugere que a base pode ter sido produzida por uma coleta sistemática (não espontânea) ou por geração sintética. A leitura prática dos drivers não muda em função disso.

![Distribuição do nps_score](figures/fig_01_dist_nps.png)
*Figura 1. Distribuição do `nps_score` na base. Distribuição centrada em 4,4, simétrica, sem o J-shape esperado.*

Aplicando os cortes padrão de NPS sobre a versão arredondada da nota, a composição da base fica:

| Classe | Faixa | Volume | Participação |
|---|---|---|---|
| Detrator | 0 a 6 | 2.001 | 80% |
| Neutro | 7 a 8 | 351 | 14% |
| Promotor | 9 a 10 | 148 | 6% |

O NPS agregado da base aparece em **-74**, ou seja, há 74 detratores líquidos para cada 100 clientes. O cenário aparenta ser severo em qualquer leitura de mercado.

---

## 3. O que move o NPS

O cruzamento de cada feature com a target indica que dois grupos de variáveis explicam quase tudo, e um terceiro grupo aparece como praticamente inerte.

![Correlação das features com nps_score](figures/fig_03_corr_nps_bars.png)
*Figura 2. Correlação de cada feature numérica com `nps_score`. Drivers operacionais negativos à esquerda; proxies pós-evento à direita; idade, tenure e perfil de compra próximos de zero.*

Os drivers operacionais que parecem ser relevantes para ação, porque a empresa pode atuar sobre eles, são quatro:

| Driver | Correlação com NPS | Leitura |
|---|---|---|
| `delivery_delay_days` | -0,60 | Driver mais forte da base |
| `complaints_count` | -0,50 | Captura fricção pós-venda |
| `customer_service_contacts` | -0,35 | Mede o mesmo fenômeno de reclamações (correlação 0,75 entre as duas) |
| `resolution_time_days` | -0,19 | Complementar, parece pertencer a um pipeline paralelo |

As variáveis `csat_internal_score` (correlação +0,56) e `repeat_purchase_30d` (correlação +0,57) também aparecem como fortemente correlacionadas, mas podem ser posteriores ou paralelas à coleta do NPS. Por isso, não parecem ser features de investigação de causa raiz do problema em questão, mas sim manifestações sobre o mesmo fenômeno. 

Idade, tempo de relacionamento (tenure), valor do pedido, parcelas, frete e quantidade de itens apresentam correlações fracas entre -0,04 e +0,04, além de pouco significativas do ponto de vista estatístico. A região do cliente também não parece influenciar o NPS, com diferenças entre as cinco regiões praticamente nulas.

**Achado relevante 1**: `delivery_time_days` (tempo total de entrega) tem correlação praticamente zero com NPS, enquanto `delivery_delay_days` (atraso em relação ao prazo prometido) tem -0,60. Em outras palavras, o cliente parece não se incomodar com o tempo absoluto, e sim com a quebra da promessa de prazo.

**Achado relevante 2**: a correlação entre atraso e número de reclamações é de apenas 0,19, ou seja, atraso e reclamações parecem operar como frentes parcialmente independentes. Duas leituras são compatíveis com esse padrão. Na primeira, o cliente que sofre atraso vira detrator silencioso, sem chegar a abrir reclamação formal. Na segunda, o cliente reclama sobre o atraso, mas o atendimento pode não ter alçada para resolver queixas dessa natureza, o que mantém logística de entrega e canal de pós-venda como processos paralelos. Em ambos os casos, a operação se beneficiaria de investigar a conexão (ou a ausência dela) entre os dois canais.

---

## 4. Pontos de ruptura

Olhando o NPS médio em função do valor de cada driver, aparecem rupturas claras e quantificáveis na experiência do cliente. O critério adotado para identificar o ponto de ruptura foi o intervalo entre dois valores consecutivos da feature em que se observa o maior delta de queda do NPS médio.

### Atraso na entrega

![NPS médio por dia de atraso](figures/fig_05_atraso_nps.png)
*Figura 3. NPS médio em função do número de dias de atraso na entrega.*

| Atraso | NPS médio | Classificação |
|---|---|---|
| 0 dia | 6,86 | Próximo a Neutro/Promotor |
| 1 dia | 5,55 | Detrator |
| 2 dias | 4,58 | Detrator |
| 3 dias | 3,44 | Detrator profundo |
| 5+ dias | < 1,5 | Detrator extremo |

A maior queda acontece entre 0 e 1 dia de atraso (delta de -1,31). A primeira falha de promessa de prazo parece tirar o cliente da zona positiva.

### Volume de reclamações

![NPS médio por número de reclamações](figures/fig_06_reclamacoes_nps.png)
*Figura 4. NPS médio em função do número de reclamações registradas pelo cliente.*

| Reclamações | NPS médio | Classificação |
|---|---|---|
| 0 | 8,52 | Neutro/Promotor |
| 1 | 7,77 | Neutro |
| 2 | 6,05 | Detrator borderline |
| 3+ | < 5 | Detrator |

A maior queda ocorre entre 1 e 2 reclamações (delta de -1,72), o que aponta esse intervalo como o ponto de ruptura mais brusco da análise. Importante registrar que apenas 23 clientes da base (menos de 1%) têm zero reclamações, ou seja, fricção pós-venda parece ser a regra e não a exceção.

### Outras alavancas

Cada contato adicional do cliente com o atendimento parece custar entre 0,5 e 1 ponto de NPS. Mesmo o cliente com zero contatos com SAC tem NPS médio de 5,54, já na zona detratora, o que reforça a hipótese de que parte do problema vem de antes do SAC, na entrega. Quanto ao tempo de resolução, o efeito parece existir mas é mais difuso, sem ponto de ruptura tão nítido quanto os anteriores (quedas mais constantes entre os pontos).

---

## 5. Perfil dos detratores e dos promotores

A comparação de perfis médios entre as três classes mostra com nitidez onde está a diferença e, principalmente, onde ela não está. Ainda que com uma abordagem mais simples de observação de dados que métodos estatísticos mais rigorosos (ROC, KS, GINI  etc.), podemos entender a existência ou não de algum efeito discriminatório entre as classes.

| Atributo | Detrator | Neutro | Promotor |
|---|---|---|---|
| Idade média (anos) | 43,4 | 43,2 | 43,8 |
| Tenure médio (meses) | 61,7 | 58,3 | 63,9 |
| Valor médio do pedido (R$) | 429,69 | 452,70 | 452,30 |
| **Atraso de entrega (dias)** | **2,47** | **1,19** | **0,73** |
| **Reclamações (qtd.)** | **4,52** | **2,85** | **2,26** |
| **Contatos com SAC (qtd.)** | **1,66** | **1,07** | **0,70** |
| Tempo de resolução (dias) | 5,73 | 4,72 | 3,95 |
| CSAT interno | 2,45 | 4,54 | 5,83 |
| Recompra em 30 dias | 0% | 20% | 100% |

As três primeiras linhas (idade, tenure, valor do pedido) são praticamente idênticas entre as classes. As linhas em destaque mostram diferenças expressivas, e todas são variáveis operacionais.

A leitura visual dos contrastes operacionais reforça o ponto:

![Boxplot dos drivers operacionais por classe NPS](figures/fig_04_boxplot_drivers_por_classe.png)
*Figura 5. Boxplot dos quatro drivers operacionais por classe NPS. As distribuições parecem se separar com clareza entre detratores, neutros e promotores.*

A composição de classes por região reforça ainda a leitura horizontal do problema:

![Composição de classes por região](figures/fig_07_regiao_classes.png)
*Figura 6. Composição de classes NPS por região do cliente. As cinco regiões apresentam entre 79% e 81% de detratores, sem diferença prática.*

**O contraste entre detratores e promotores não parece estar em quem é o cliente, e sim no que aconteceu na operação. A análise não identifica um tipo de cliente especificamente propenso a virar detrator. O que se observa é um tipo de experiência que tende a produzir detrator.**

---

## 6. Respostas executivas às quatro perguntas do briefing

| Pergunta | Resposta |
|---|---|
| Quais fatores parecem mais críticos para a satisfação? | Atraso na entrega em relação ao prazo prometido (correlação -0,60 com NPS) e volume de reclamações (-0,50). Tempo de resolução é uma alavanca complementar importante (-0,19) que deve ser melhor inestigada. Idade, tenure, valor do pedido, parcelamento, frete e região aparecem como irrelevantes. O tempo absoluto de entrega tampouco influencia, o que parece importar é a quebra da promessa de prazo, não a velocidade. |
| O que mais gera detratores? | A combinação de atraso na entrega e múltiplas reclamações. Detratores médios têm 2,5 dias de atraso (versus 0,7 nos promotores) e 4,5 reclamações (versus 2,3). Atraso e reclamações parecem operar como frentes parcialmente independentes, o que sugere que parte dos clientes atrasados pode estar virando detrator silencioso (sem abrir reclamação) ou reclamando sobre atraso sem encontrar resolutividade no atendimento. |
| Existe algum ponto de ruptura na experiência do cliente? | Sim, e bem visíveis. O primeiro dia de atraso parece tirar o cliente da zona neutra/promotra (queda de -1,31 ponto). A segunda reclamação leva o cliente no limiar de detrator (queda de -1,72 ponto, o ponto de ruptura mais brusco da análise). Cada contato adicional com o SAC parece custar entre 0,5 e 1 ponto. As rupturas parecem começar cedo, sugerindo pouca folga operacional. |
| Que tipo de cliente tende a ter NPS mais alto ou mais baixo? | Nenhum perfil específico. Como mostrado na seção 5, idade, tenure, região, valor do pedido e perfil de compra praticamente não diferenciam detratores e promotores. A pergunta correta parece ser qual perfil de experiência produz detrator, e a resposta vem dos drivers operacionais discutidos nas seções 3 e 4. |

---

## 7. Recomendações práticas

A leitura combinada dos achados sugere três frentes prioritárias para ação.

1. **Atraso na entrega como prioridade número um.** Reduzir o atraso médio de 2,2 dias para 1 dia pode mover o NPS médio de compra em aproximadamente 1,2 ponto. A meta operacional sugerida é de entregar no prazo prometido, muito mais que em reduzir o leadtime de entrega. Um tipo de medida a ser tomada poderia ser a elaboração de um sistema/modelo de ranqueamento de transportadoras e entragores parceiros para penalizar ou, no limite, caducar a prestação de serviço com o e-commerce. 

2. **Investigação dos motivos de reclamação e da resolutividade do atendimento.** As correlações fracas entre atraso de entrega e número de reclamações (0,19), bem como a de atraso com tempo de resolução (0,02), sugerem que parte das reclamações pode não estar sendo sobre atraso, ou que o atendimento pode não ter alçada para resolver queixas relacionadas a entrega. Esse seria o ponto de partida para um diagnóstico operacional mais específico. Um ponto interessante seria investigar se o atendimento possui as alçadas adequadas para resolver com eficácia os principais motivos de reclamação por atraso (como extravios, problemas cadastrais e contato com a transportadora responsável).

3. **Sistema de alertas operacionais, não baseado em perfil de cliente.** A retenção de clientes pode ser acionada por evento operacional (atraso confirmado, reclamação aberta, mais de um contato com SAC), em vez de por idade, tenure, região ou perfil de compra. Nesse cenário, classificar clientes atritados no CRM pode ser uma estratégia válida para ações *pontuais* de encantamento, buscando aplacar sua eventual frustração em função da má experiência teve e, assim à reboque, estancar a probabilidade de notas baixas de NPS que ele poderia dar na pesquisa. No entanto, vale a ressalva de que isso não resolve a causa raiz e não deve ser instrumentalizado sistematicamente, sob o risco de tornar-se um recurso conveniente para manipular o indicador em vez de solucionar o problema (o famoso 'enxugar gelo').

---

## 8. Limitações e ressalvas

A análise traz três pontos de cautela importantes para o uso dos resultados.

- A base é uma fotografia única do estado dos clientes, sem evolução temporal, e apresenta forma diferente do padrão observado em bases NPS reais (a distribuição é simétrica, sem o J-shape característico). Isso sugere que modelos e conclusões treinados nesta base podem não generalizar diretamente para dados reais de produção da empresa.
- Não está explicitado se variáveis como `complaints_count`, `customer_service_contacts` e `resolution_time_days` são por pedido ou acumuladas no histórico do cliente. A análise assume que são por pedido, coerente com a estrutura de um cliente por linha. Caso sejam acumuladas, os cruzamentos precisariam ser relidos com cautela.
- O `csat_internal_score` pode ser uma pesquisa pós-pedido (proxy do NPS, com risco de vazamento) ou um score de CRM pré-existente (feature legítima). Sem essa definição, as duas leituras devem ser tratadas como ressalva, e a variável fica fora de qualquer modelo preditivo por precaução.
