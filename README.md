# Tech Challenge FIAP — Análise Diagnóstica do NPS

> Análise exploratória dos drivers operacionais que impactam o Net Promoter Score (NPS) em e-commerce. Tech Challenge da Fase 1 da Pós Tech FIAP.

---

## Objetivo

O trabalho aplica as três primeiras fases do CRISP-DM (Entendimento do Negócio, Definição da Target e EDA) ao caso **NPS Preditivo** do briefing FIAP. O foco é **diagnóstico**, não preditivo. A pergunta orientadora é:

> **Quais são os principais fatores que agridem o NPS?**

A entrega traduz o NPS em alavancas operacionais que a empresa pode endereçar, com recomendações práticas baseadas nos achados da análise exploratória da base disponibilizada pelo desafio.

---

## Estrutura do repositório

```
.
├── README.md                          # este arquivo
├── requirements.txt                   # dependências Python
├── data/
│   └── desafio_nps_fase_1.csv         # base original do desafio
├── notebooks/
│   └── 03_eda.ipynb                   # análise exploratória completa
├── reports/                           # documentação executiva (Markdown)
│   ├── 01_business_understanding.md   # Bloco 1 — Entendimento do Negócio
│   ├── 02_target_definition.md        # Bloco 2 — Definição da Target
│   ├── 03_eda_report.md               # Bloco 3 — Síntese executiva da EDA
│   └── figures/                       # gráficos referenciados em 03_eda_report.md
└── slides/
    ├── 04_deck.pdf                    # deck executivo (PDF)
    └── 04_deck.pptx                   # deck executivo (editável)
```

---

## Base de dados

Arquivo `data/desafio_nps_fase_1.csv`, fornecido pelo desafio. Contém **2.500 clientes**, cada um com um único pedido associado, e 19 atributos cobrindo perfil do cliente, dados do pedido, performance logística, atendimento, comportamento subsequente e indicadores de satisfação.

| Bloco | Variáveis |
|---|---|
| Cliente | `customer_id`, `customer_age`, `customer_region`, `customer_tenure_months` |
| Pedido | `order_id`, `order_value`, `items_quantity`, `discount_value`, `payment_installments` |
| Logística | `delivery_time_days`, `delivery_delay_days`, `freight_value`, `delivery_attempts` |
| Atendimento | `customer_service_contacts`, `resolution_time_days` |
| Pós-evento | `complaints_count`, `repeat_purchase_30d`, `csat_internal_score` |
| **Target** | **`nps_score`** (0 a 10, contínuo na base) |

A descrição completa de cada variável está em `reports/02_target_definition.md` e no PDF do briefing original.

---

## Metodologia

A análise segue as três primeiras fases do CRISP-DM:

| Fase | Artefato | Conteúdo |
|---|---|---|
| 1. Entendimento do Negócio | `reports/01_business_understanding.md` | Contexto, pergunta orientadora, importância do NPS em e-commerce, áreas beneficiadas, indicadores complementares de mercado |
| 2. Definição da Target | `reports/02_target_definition.md` | Variável-alvo, justificativa, momento de coleta na jornada, riscos de uso inadequado |
| 3. Análise Exploratória | `notebooks/03_eda.ipynb` + `reports/03_eda_report.md` | Inspeção, qualidade, distribuição da target, drivers, pontos de ruptura, perfil das classes, recomendações |

A modelagem preditiva (item 4 do briefing) é **opcional** e **não foi incluída** nesta entrega, conforme decisão de escopo do projeto. Os achados do EDA são tratados como diagnósticos prontos para informar ações operacionais, não como features de um modelo de predição.

---

## Principais achados

A análise concentra a explicação do NPS em **dois drivers operacionais**:

| Driver | Correlação com NPS | Ponto de ruptura |
|---|---|---|
| Atraso na entrega (`delivery_delay_days`) | -0,60 | Maior queda entre 0 e 1 dia (-1,31 ponto) |
| Volume de reclamações (`complaints_count`) | -0,50 | Maior queda entre 1 e 2 reclamações (-1,72 ponto) |

Outros achados relevantes:

- **NPS agregado da base: -74**, com 80% dos clientes na faixa detratora.
- O **tempo absoluto de entrega não influencia o NPS** (correlação ≈ 0). O que importa é a quebra do prazo prometido.
- **Atraso e reclamações operam como frentes parcialmente independentes** (correlação 0,19 entre eles), o que sugere desconexão entre logística e canal de pós-venda.
- Demografia, tenure, região, valor do pedido e perfil de compra **não discriminam** detratores de promotores. O contraste entre as classes está nos eventos operacionais, não nas características do cliente.

Para detalhes, ver `reports/03_eda_report.md`.

---

## Recomendações principais

1. **Atraso como prioridade número um.** Reduzir o atraso médio de 2,2 para 1 dia pode mover o NPS em ~1,2 ponto. A meta é cumprir o prazo prometido, não reduzir o leadtime absoluto.
2. **Investigação dos motivos de reclamação e da alçada do atendimento.** A desconexão entre logística e pós-venda sugere que ações coordenadas entre as duas áreas terão maior retorno do que ações isoladas.
3. **Sistema de alertas operacionais, não baseado em perfil de cliente.** Acionar retenção por evento (atraso confirmado, reclamação aberta, mais de um contato com SAC), com a ressalva de não transformar a ação pontual em mecanismo sistemático para mascarar o indicador.

---

## Limitações e ressalvas

A análise registra quatro pontos de cautela importantes para o uso dos resultados, detalhados em `reports/03_eda_report.md` (seção 8):

1. A base é uma fotografia única no tempo, sem evolução temporal.
2. Há ambiguidade na granularidade de algumas variáveis (por pedido vs. acumuladas no histórico do cliente).
3. O `csat_internal_score` é tratado como ressalva e fica fora de qualquer modelo preditivo por precaução.
4. Em NPS real, **o verbatim do cliente é o que mais importa**. O comentário do detrator é onde mora a dor concreta. O passo natural seria cruzar as features identificadas neste estudo com os pontos de dor extraídos dos verbatins.

---

## Como reproduzir

### Requisitos

- Python 3.10 ou superior.
- Dependências em `requirements.txt`.

### Instalação

```bash
# clonar o repositório
git clone <URL-DO-REPO>
cd <NOME-DO-REPO>

# (recomendado) criar ambiente virtual
python -m venv venv
source venv/bin/activate          # Linux/macOS
venv\Scripts\activate             # Windows

# instalar dependências
pip install -r requirements.txt
```

### Execução

```bash
# abrir o Jupyter
jupyter notebook notebooks/03_eda.ipynb
```

Executar as células do notebook em ordem. A base CSV em `data/` é carregada automaticamente. Não é preciso baixar nada além do que está no repositório.

---

## Entregáveis

| Entregável | Localização |
|---|---|
| Bloco 1 — Entendimento do Negócio | [`reports/01_business_understanding.md`](reports/01_business_understanding.md) |
| Bloco 2 — Definição da Target | [`reports/02_target_definition.md`](reports/02_target_definition.md) |
| Bloco 3 — EDA (notebook) | [`notebooks/03_eda.ipynb`](notebooks/03_eda.ipynb) |
| Bloco 3 — Síntese executiva | [`reports/03_eda_report.md`](reports/03_eda_report.md) |
| Deck executivo (PDF) | [`slides/04_deck.pdf`](slides/04_deck.pdf) |
| Deck executivo (PowerPoint) | [`slides/04_deck.pptx`](slides/04_deck.pptx) |
| Vídeo executivo (até 5 min) | [Google Drive](https://drive.google.com/file/d/1vMRk6ofce9h5qiwyE8h8boCZmfSoI-p7/view?usp=drive_link) |

---

## Autor

**Pedro Henrique Martinez** — Pós Tech FIAP, Fase 1.

---

## Notas finais

- A entrega cobre os blocos 1, 2 e 3 do briefing. O bloco 4 (modelo preditivo) é opcional e foi excluído por decisão de escopo.
- O foco do trabalho é diagnóstico: identificar o que agride o NPS para propor ações operacionais. A modelagem preditiva mencionada nas limitações é uma extensão natural para fases futuras, e os riscos de seu uso indevido (vazamento, gaming via interpretabilidade) estão registrados em `reports/02_target_definition.md`.
