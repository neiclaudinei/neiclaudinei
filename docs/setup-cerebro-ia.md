# Setup do Cérebro de IA — plano e status

Status: **PENDENTE — nada foi instalado nem alterado no PC ainda.**
Motivo: a sessão na nuvem não acessa o computador (IdeapadS145). As pastas
`Cerebro-de-IA` e `Projetos Claude` aparecem como indisponíveis para sessões
na nuvem no Remote Control.

## Local único da verdade

Decisão do dono: o cérebro principal fica no Google Drive, na pasta mais antiga
e maior (`G:\Meu Drive\Cerebro-de-IA`). Tudo do cérebro deve ser centralizado ali.
Qualquer cópia encontrada no desktop foi direcionada por engano e deve ser
conferida antes de apagar.

- Cofre Obsidian: `G:\Meu Drive\Cerebro-de-IA` (memória canônica: nota `MEMORY`).
- Regras para o cofre no Drive: `.env` nunca no Drive; pasta `.obsidian`
  excluída da sincronização ou modo espelhado, para evitar conflito de plugin.
- Projeto de dados: `G:\Meu Drive\Projetos Claude\MBA Vingadores`.
- Registro deste plano: `docs/setup-cerebro-ia.md` no repositório
  `neiclaudinei/neiclaudinei`, branch `claude/friendly-brahmagupta-nrl335`.

## Método recomendado (tudo gratuito, exceto onde indicado)

1. **Memória:** o cofre Obsidian é a fonte da verdade. `import-memory` e
   `Cowork Memory` só puxam informação para dentro do cofre, nunca o contrário.
2. **Coleta:** script Python agendado pelo Agendador de Tarefas do Windows.
   Sem n8n, sem Docker.
3. **Armazenamento e transformação:** DuckDB (arquivo `.duckdb` local) +
   pandas para consolidar. Power Query continua para o que já existe no cofre.
4. **Dashboard:** Power BI Desktop (grátis). Compartilhar por Drive com o
   `.pbix` ou PDF. Link compartilhável no Power BI Service exige Power BI Pro (pago).
5. **Modelo:** Sonnet para mexer em dados; Haiku para perguntas rápidas.
6. **Modo:** Normal no cofre. Automático só em pasta descartável.
7. **Sincronização:** `.env` não fica no Drive (usar variável de ambiente).
   `.obsidian` excluída da sincronização ou modo espelhado.

## Checklist de instalação (PowerShell no PC)

```bash
winget install -e --id Python.Python.3.12
winget install -e --id Obsidian.Obsidian
python -m pip install pandas openpyxl duckdb
irm https://claude.ai/install.ps1 | iex
python --version
claude --version
python -c "import duckdb, pandas; print('ok', duckdb.__version__, pandas.__version__)"
```

Status de cada item: [ ] Python  [ ] Obsidian  [ ] pandas/openpyxl/duckdb  [ ] Claude Code CLI

## Para liberar a conexão com o PC

Ativar o Remote Control para `Cerebro-de-IA` e `Projetos Claude` no app
Claude Desktop (Configurações → Claude Code → Remote Control) e atualizar o app
se necessário. Depois, pedir nova tentativa nesta sessão.

## Pendências

- Confirmar se Obsidian e Claude Code CLI já estão instalados.
- Verificar se o cofre está em modo de sincronização "streaming" ou "espelhado".
- Revisar quais skills e plugins não serão usados e podem ser removidos.
- Decidir a fonte da verdade da memória (proposta: cofre Obsidian).
