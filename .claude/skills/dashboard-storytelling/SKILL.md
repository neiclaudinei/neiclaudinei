---
name: dashboard-storytelling
description: Monta dashboards e análises de negócio em duas etapas. Primeiro escolhe o nível do público (estratégico, tático ou operacional) e define quem usa, com que frequência e qual decisão tomar. Depois conta a análise como uma história de dado à recomendação (o que aconteceu, por que, impacto, risco ou oportunidade e ação). Use ao criar, revisar ou explicar dashboards, relatórios, apresentações de resultado ou qualquer pedido do tipo "o que mostrar para a diretoria/gestores/operação" e "como apresentar esses números".
---

# Dashboard por público + Data Storytelling

Use esta skill em duas partes, sempre nesta ordem:

1. **Definir o público e o dashboard certo** (quem vê, com que frequência, que decisão toma).
2. **Escrever a narrativa de dados** (do número à recomendação de ação).

Não pule a parte 1: um dashboard sem público definido vira um painel cheio de números que ninguém usa.

---

## Parte 1: Escolher o dashboard certo para cada público

Antes de desenhar qualquer indicador, responda três perguntas:

- **Quem vai usar a informação?**
- **Com qual frequência** ela será consultada?
- **Qual decisão** esse público precisa tomar a partir dela?

Depois, classifique o público em um dos três níveis:

| Nível | Pergunta que responde | Horizonte | Tipo de dashboard | Exemplos de indicadores |
|---|---|---|---|---|
| **Estratégico** (topo da pirâmide) | "A empresa está indo na direção certa?" | Longo prazo | Sintético, visão consolidada, orientado à direção | Receita, margem, market share, ROIC, avanço do plano estratégico |
| **Tático** (meio) | "Os planos das áreas estão sendo cumpridos?" | Médio prazo | Desdobramento por área, com drill-down | Produtividade por equipe, capacidade, orçamento vs. realizado, qualidade, andamento de projetos |
| **Operacional** (base) | "O que precisa de ação hoje?" | Curto prazo | Detalhado, frequente, acionável | Prazo, retrabalho, fila, entregas no padrão, horas extras, absenteísmo |

### Regras de construção

- **Nem todo público precisa ver o mesmo dashboard.** Executivos precisam de direção; gestores táticos, de acompanhamento; operação, de controle e ação rápida.
- **Quanto mais alto o nível, menos indicadores e mais síntese.** Quanto mais baixo, mais detalhe, mais frequência de atualização e mais alertas acionáveis.
- Cada indicador precisa estar ligado a uma decisão. Se não há decisão associada, não entra no dashboard.
- Não misture níveis num mesmo painel sem separação visual clara.

### Entregável da parte 1

Antes de construir, registre (em tabela curta):

| Campo | Preencher |
|---|---|
| Público | Cargo ou grupo |
| Nível | Estratégico / Tático / Operacional |
| Frequência | Diária, semanal, mensal, trimestral |
| Decisão | Ação concreta que o público toma com a informação |
| Indicadores (máx. 5 a 7 no topo) | Lista priorizada |
| Drill-down | Quais detalhes ficam um clique abaixo |

---

## Parte 2: Do dado à recomendação (Data Storytelling)

Data storytelling é transformar dados em uma narrativa clara que conecta **análise, contexto e propósito**, e termina em uma **recomendação de ação**. Serve para dar sentido aos números, engajar quem lê e direcionar a decisão.

Monte a história em cinco perguntas, nesta ordem:

| # | Pergunta | Papel | O que escrever |
|---|---|---|---|
| 1 | **O que aconteceu?** | Dado (fato) | O número principal e a variação. Ex.: "A margem bruta caiu de 38% para 31%." |
| 2 | **Por que aconteceu?** | Análise (causa) | As causas comprovadas pelos dados. Ex.: "Aumento de matéria-prima, maior mix de produtos de baixa margem e descontos acima do previsto." |
| 3 | **Qual o impacto?** | Contexto (impacto) | Tradução em valor, prazo ou área afetada. Ex.: "Redução de R$ 420 mil no resultado do mês." |
| 4 | **Qual o risco ou a oportunidade?** | Insight (consequência) | O que acontece se nada mudar, ou o ganho possível. Ex.: "Se a tendência continuar, o EBITDA do trimestre ficará 12% abaixo do forecast." |
| 5 | **Qual ação é recomendada?** | Recomendação (ação) | Uma ação concreta, com responsável e prazo, quando possível. Ex.: "Revisar política de descontos, renegociar insumos e priorizar produtos de maior margem." |

### Como aplicar

- **Comece pelo fato, termine na ação.** A pergunta 5 é obrigatória; sem ela, é relatório, não storytelling.
- **Cada etapa deve ser sustentada por dado.** Se uma causa não tem evidência, marque como hipótese.
- **Adapte a profundidade ao público.** Para o estratégico, use as etapas 1, 3, 4 e 5 em poucas linhas. Para o operacional, detalhe as etapas 2 e 5 com números e responsáveis.
- **Use a estrutura de resumo "Da análise à decisão"** quando precisar de um quadro curto:
  - **Diagnóstico:** o que aconteceu
  - **Causa principal:** por que aconteceu
  - **Impacto:** quanto custa ou vale
  - **Recomendação:** o que fazer

---

## Fluxo de trabalho

Ao receber um pedido de dashboard, relatório ou apresentação:

1. **Identifique o público** e preencha a tabela da parte 1. Se o pedido não disser quem vai usar, pergunte antes de construir ou assuma o nível mais provável e diga qual foi a premissa.
2. **Escolha os indicadores** do nível correspondente. Limite o topo a poucos indicadores.
3. **Escreva a narrativa** com as cinco perguntas da parte 2, usando os dados disponíveis. Não invente números: se faltar dado, deixe um espaço marcado como `[dado necessário]`.
4. **Valide** cada etapa: o fato está correto? A causa está comprovada? O impacto está em valor ou prazo? O risco ou a oportunidade tem horizonte? A recomendação é executável e tem dono?
5. **Entregue** no formato pedido (dashboard, texto, slide ou tabela), com a decisão que o público deve tomar destacada no início ou no fim.

## Checklist final

- [ ] Público, nível, frequência e decisão definidos
- [ ] Indicadores coerentes com o nível (sem excesso no topo)
- [ ] Narrativa com as cinco etapas: fato, causa, impacto, risco/oportunidade, ação
- [ ] Todo número tem origem nos dados fornecidos (ou está marcado como pendente)
- [ ] A recomendação é uma ação concreta, não uma observação
- [ ] O texto diz claramente qual decisão o público precisa tomar

## Formato de saída padrão

```
Público: <quem> | Nível: <estratégico/tático/operacional> | Frequência: <...> | Decisão: <...>

Diagnóstico: <o que aconteceu, com número>
Causa principal: <por que, com evidência>
Impacto: <valor, prazo ou área>
Risco/Oportunidade: <o que muda se nada for feito, ou ganho possível>
Recomendação: <ação, responsável, prazo>
```
