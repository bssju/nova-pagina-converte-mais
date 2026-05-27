# A Nova Página Converte Mais? — Teste A/B com Abordagem Clássica e Bayesiana

Análise completa de um experimento A/B conduzido em e-commerce para avaliar se uma nova versão da landing page gera maior taxa de conversão que a página atual.

Dataset: [A/B Testing](https://www.kaggle.com/datasets/zhangluyuan/ab-testing) — 294.478 sessões de usuários ao longo de 21 dias.

---

## Resultados

### Power Analysis

| Parâmetro | Valor |
|---|---|
| MDE (efeito mínimo relevante) | +1 p.p. de conversão |
| Tamanho necessário por grupo | ~17.500 |
| Tamanho real por grupo | ~145.000 |
| Poder real do experimento | >99% |

O experimento estava amplamente superdimensionado — a ausência de efeito não é falso negativo.

### Verificação de Sanidade

| Verificação | Resultado |
|---|---|
| Vazamento (usuários em ambos os grupos) | Mínimo — descartado |
| Inconsistências grupo × página | Corrigidas (~3.894 registros) |
| Sample Ratio Mismatch (SRM) | ✓ Não detectado |
| Distribuições horárias equivalentes | ✓ KS-test não rejeita H₀ |

### Teste Frequentista (Z-Test)

| Métrica | Controle | Tratamento |
|---|---|---|
| Usuários | ~145.274 | ~145.310 |
| Taxa de conversão | 12,04% | 11,88% |
| Diferença | −0,16 p.p. | |
| IC 95% da diferença | [−0,0034, +0,0002] | |
| p-value | 0,1899 | |
| Conclusão | **Não rejeitar H₀** | |

### Teste Bayesiano

| Métrica | Valor |
|---|---|
| P(tratamento > controle) | ~44% |
| Expected Loss (tratamento) | 0,0014% |
| Expected Loss (controle) | 0,0007% |
| Decisão | **Manter página atual** |

### Análise de Segmentação

- Nenhum dia da semana apresentou efeito positivo consistente do tratamento
- Novelty effect não detectado — diferença entre grupos estável ao longo das semanas
- Distribuições horárias equivalentes entre grupos (KS-test p > 0,05)

---

## Estrutura

```
nova-pagina-converte-mais/
├── analise_ab_landing_page.ipynb
└── README.md
```

---

## Etapas do Projeto

### 1. Análise Exploratória (EDA)

- Distribuição dos grupos, taxa de conversão bruta e balanço entre controle e tratamento
- Padrão temporal diário — verificação de estabilidade e ausência de viés de calendário
- Distribuição intra-dia com KS-test — verificação de que os grupos foram expostos nos mesmos horários

### 2. Power Analysis

Realizado em dois sentidos:

**Prospectivo:** dado o MDE de +1 p.p. que o negócio considera relevante, qual o tamanho mínimo por grupo? Resultado: ~17.500 usuários por grupo com poder de 80%.

**Retrospectivo:** dado o tamanho real (~145k por grupo), o experimento tinha poder estatístico >99% — qualquer efeito real de 1 p.p. ou mais seria detectado com certeza. A ausência de efeito é conclusiva, não inconclusiva.

### 3. Verificação de Sanidade

Quatro verificações antes de qualquer teste estatístico — problemas na aleatorização invalidam qualquer resultado independente do p-value:

| Verificação | Descrição |
|---|---|
| Vazamento | Usuários que apareciam em ambos os grupos foram identificados e descartados |
| Consistência grupo × página | Registros onde controle viu new_page (ou vice-versa) foram removidos |
| Sample Ratio Mismatch | Chi-squared test para verificar se a divisão 50/50 é compatível com aleatorização |
| Equivalência horária | KS-test para verificar se os grupos foram expostos nos mesmos horários do dia |

### 4. Teste Clássico (Frequentista)

Z-test bilateral para diferença de proporções com α = 0,05. Teste bilateral porque tanto melhora quanto piora da nova página são igualmente relevantes para a decisão.

- IC 95% da diferença contém zero → efeito observado é compatível com ruído aleatório
- p-value > 0,05 → não há evidência para rejeitar H₀

### 5. Teste Bayesiano

Modelo Beta-Binomial com prior não-informativa Beta(1,1):

- **P(tratamento > controle) ≈ 44%** — sem convicção para adotar a mudança
- **Expected Loss** como métrica de decisão — quantifica a perda esperada ao escolher cada opção

### 6. Análise de Segmentação

Verificação de heterogeneidade do efeito em dois eixos:

- **Por dia da semana:** nenhum dia apresentou efeito positivo consistente — o não-efeito é homogêneo
- **Por semana do experimento:** teste formal de novelty effect via correlação de Pearson entre semana e diferença entre grupos — não detectado

---

## Por que esta análise vai além do padrão

A maioria das análises do mesmo dataset para no z-test. Este notebook inclui:

- **Power Analysis prospectivo e retrospectivo** — dimensionamento correto antes de interpretar resultados
- **Quatro verificações de sanidade** incluindo KS-test de equivalência horária
- **Expected Loss bayesiano** — métrica de decisão mais direta que o p-value para contextos de negócio
- **Detecção formal de novelty effect** — confirma que o resultado é estável e não transitório

---

## Conclusão

A nova página não demonstrou superioridade estatística sobre a página atual. Os dois frameworks convergem para a mesma decisão: **manter a página atual**.

O experimento estava superdimensionado — o poder real era >99%, garantindo que a ausência de efeito é conclusiva. A análise de segmentação confirmou que o resultado é homogêneo entre dias da semana e estável ao longo do tempo.

**Recomendação:** não lançar a nova página. O time de produto deveria:
1. Analisar métricas intermediárias (scroll depth, cliques em CTAs) para identificar onde o funil quebra
2. Formular uma hipótese mais específica sobre qual elemento da página impacta a conversão
3. Testar uma mudança mais direcionada com MDE realista para o contexto

---

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4C9BE8?style=flat&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

---

*Juliana Burato — 2026*
