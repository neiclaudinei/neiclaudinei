# Catálogo: o que veio dos 5 guias e o que virou skill ou agente

Data: 2026-12-10. Fonte: cinco PDFs de uma página cada (guias de prompts de
um curso de IA em português). Os PDFs foram lidos como imagem de página, em
resolução baixa. Por isso os textos das skills foram escritos a partir da
estrutura de cada guia, não copiados palavra por palavra.

## Avaliação do conteúdo

| Guia | O que tem de útil | O que é só marketing | Decisão |
|---|---|---|---|
| 5 prompts para apresentação | Sequência de 5 prompts na mesma conversa (roteiro, slides, ganchos, visual, fala). Entrega em PowerPoint depende do plano e de "Code execution" ativado. | Bônus e links de venda | Skill `criar-apresentacao` |
| 10 prompts para aprender e trabalhar | 4 de estudo (quiz, explicar de volta, folha de estudo, plano de 2 semanas) e 4 de trabalho (aumento, e-mail difícil, decidir entre duas opções, ata). A entrevista e as linhas de currículo se repetem com o guia de currículo. | Chamada de aula | Skills `estudar-com-claude` e `tarefas-do-trabalho` |
| 5 portas para proteger app de IA | Checklist de segurança real (segredos, rate limit, chave no front, acesso ao banco, auditoria). É um procedimento de leitura de código, com contexto isolado. | Ferramenta de pentest externa (Strix) e o plugin de segurança são opcionais | Agente `auditor-seguranca-app` (somente leitura) |
| 5 prompts para currículo | Comparação com a vaga, filtro ATS, checklist, carta, treino STAR. Fluxo de conversa. | Nenhum relevante | Skill `preparar-vaga` (inclui entrevista e linhas de currículo) |
| Dashboard com Claude Code | Passos para definir objetivo, métricas, conectores, layout, artifact e rotina agendada. | Links de venda | Skill `dashboard-claude-code` |

## Por que skill e por que agente

- **Skill**: procedimento que roda na conversa principal, com perguntas e
  etapas. Precisa do contexto da pessoa (currículo, tema, métricas). Os cinco
  guias de prompt entram aqui, porque o valor está na ordem das perguntas.
- **Agente**: tarefa que lê muitos arquivos, não precisa de contexto da
  conversa e deve voltar só com um relatório. A auditoria de segurança se
  encaixa: ela lê o projeto inteiro e não deve alterar nada. Por isso o agente
  tem apenas ferramentas de leitura.

## Itens que ficaram de fora (e por quê)

- Dicas de "bônus" e links para aulas: não são procedimento.
- Ferramentas de ataque (Strix) como passo automático: não foram incluídas.
  O agente só lê código. Teste dinâmico contra um app real deve ser uma
  decisão explícita da pessoa dona do app, com escopo definido.
- Passo 1 do guia de segurança (instalar Claude Code, Docker): é setup da
  máquina, não cabe em skill.

## Onde está cada coisa

- `.claude/skills/criar-apresentacao/SKILL.md`
- `.claude/skills/estudar-com-claude/SKILL.md`
- `.claude/skills/tarefas-do-trabalho/SKILL.md`
- `.claude/skills/preparar-vaga/SKILL.md`
- `.claude/skills/dashboard-claude-code/SKILL.md`
- `.claude/agents/auditor-seguranca-app.md`

## Relação com o cérebro oficial

O `docs/setup-cerebro-ia.md` define que o cérebro oficial é a pasta
`Cerebro-de-IA` no Drive do PC, e que skills só devem ser registradas depois
que o kit estiver reinstalado no PC. Esta sessão não alcança essa pasta.
Para consolidar no PC, copie `.claude/skills/` e `.claude/agents/` para a pasta
do kit, conferindo antes de sobrescrever.
