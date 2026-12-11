---
name: dashboard-claude-code
description: Use quando a pessoa quiser montar um painel (dashboard) de métricas com o Claude - definir objetivo e decisões, escolher poucas métricas, conectar fontes de dados, desenhar o layout, montar o painel como artifact e agendar atualização diária.
---

# Dashboard com o Claude

Painel bom começa pela **decisão** que ele ajuda a tomar, não pelo gráfico.
Siga os passos na mesma conversa. Não avance se o passo anterior estiver vago.

## Passo 1 - Definir o objetivo
- Pergunte: qual decisão o painel precisa apoiar, quem vai olhar, com que frequência.
- Entregue: 1 frase de objetivo e de 2 a 4 decisões que ele precisa ajudar a tomar.

## Passo 2 - Escolher métricas
- Liste todas as métricas que a pessoa imagina, depois corte para **5 no máximo**.
- Para cada métrica: nome, fórmula em uma linha, fonte, frequência de atualização.
- Se a métrica não muda nenhuma decisão do Passo 1, ela sai.

## Passo 3 - Conectar fontes de dados
- Liste as ferramentas que contêm os dados (planilha, CRM, financeiro, analytics, etc.).
- Verifique conectores disponíveis na conta (configurações de conectores do Claude).
- Se o conector não existir, a alternativa é exportar CSV ou planilha e anexar.
- Não invente dados para preencher. Marque `[SEM DADO]`.

## Passo 4 - Desenhar o layout
- Mostre a ordem: o indicador principal no topo, depois tendência, depois detalhe.
- Peça referências se a pessoa tiver (imagens ou exemplos) e explique a escolha de cada gráfico em uma linha.
- Para gráficos e cores, siga a skill `dataviz` quando disponível.

## Passo 5 - Montar o painel
- Gere o painel como artifact (HTML) com os dados reais já conectados ou anexados.
- Inclua data de atualização e a fonte de cada número.
- Se o painel for usado por outras pessoas, avise que os dados precisam de acesso compartilhado.

## Passo 6 - Atualização automática (opcional)
- Para atualizar sozinho: use uma tarefa agendada (rotina) do Claude Code, com instrução completa e fonte de dados definida.
- Antes de agendar, rode uma vez manualmente e confira os números.
- Se a rotina falhar, o painel mostra a data da última atualização bem visível.

## Armadilhas a evitar
- Painel com mais de 5 métricas que ninguém abre.
- Número sem fonte ou sem data.
- Gráfico bonito que não responde nenhuma das decisões do Passo 1.
