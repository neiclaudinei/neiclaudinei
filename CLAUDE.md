# Regra do cérebro: um único lugar

Existe **um único cérebro** de IA: a pasta `Cerebro-de-IA` no **computador (C:)**, aberta no Obsidian. Ela é a fonte da verdade para toda memória, regra, decisão e comando.

- **Não** gravar nada no Google Drive (G:). Essa cópia ficou para trás e não é mais referência. Só será apagada quando o dono confirmar que o C: está completo.
- **Não** criar memória nova em outros lugares (auto-memória local, outras pastas, outras contas).
- Toda alteração no cérebro deve ser feita **na própria pasta do C:**, por uma sessão que esteja rodando no PC (Claude Code aberto na pasta, ou `claude remote-control` nela).

## O que fazer numa sessão na nuvem (como esta)

A sessão na nuvem não enxerga o C:. Então ela não grava no cérebro. Quando houver algo que precise ir para o cérebro:

1. Registrar o item em `docs/pendencias-cerebro.md` neste repositório, com data, o que é e onde deve ir no cérebro (ex.: `_memoria/` ou `regras`).
2. Avisar o dono de que o item está pendente para ser levado ao cérebro pelo PC.

Esse arquivo é só uma fila de pendências. Quando o item for aplicado no C:, a linha deve ser marcada como feita.

## O que está instalado neste repositório (para não reinstalar)

Tudo que precisa sobreviver a uma sessão limpa fica commitado aqui. Uma sessão nova que abrir este repositório já recebe tudo abaixo, sem instalar de novo:

- **Skills do projeto** em `.claude/skills/`: `criar-apresentacao`, `dashboard-claude-code`, `dashboard-storytelling`, `estudar-com-claude`, `preparar-vaga`, `tarefas-do-trabalho`.
- **Agente** em `.claude/agents/`: `auditor-seguranca-app`.
- **Dependência** em `package.json`: `playwright` 1.63.0. Para instalar numa sessão nova, rodar `npm install`.
- **Documentação** em `docs/`: `setup-cerebro-ia.md`, `catalogo-skills-e-agentes.md` e `pendencias-cerebro.md`.

Skills que não estiverem em uso podem ser removidas de `.claude/skills/` num commit próprio, sempre com confirmação do dono. Não remover nada sem pedir antes.

## Memória desta sessão

A memória automática desta sessão (ferramentas `memory_*`) guarda apenas poucas notas e não substitui o cérebro. Não usar para registrar regras de trabalho do dono: essas vão para o cérebro, conforme acima.
