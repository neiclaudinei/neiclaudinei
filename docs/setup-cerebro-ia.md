# Setup do Cérebro de IA — plano e status

Status: **PARCIAL — Obsidian instalado; restauração do Drive feita; conexão com o PC ainda indisponível para esta sessão.**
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

## Inventário do Drive (lido pelo conector em 2026-12-10)

Pasta `G:\Meu Drive\Cerebro-de-IA`: 157 itens (51 pastas, 106 arquivos).

```
Cerebro-de-IA/
  .cowork-mem/memory.db          <- duplicado (1)
  .obsidian/                     <- configuração do cofre (manter na raiz)
  Lotomania_jogos_2026-12-08.txt <- avulso, fora de lugar
  Seu Cérebro de I.A/            <- kit inteiro, aninhado um nível abaixo
    .agents/skills/              <- duplicado de .claude/skills?
    .claude/skills/ + settings.json
    .cowork-mem/memory.db        <- duplicado (2)
    _MODELO/
    _memoria/  (equipe, estudos, jogos, metodo, pessoal, tecnicas, MEMORY.md...)
    projetos/MBA Vingadores/
    AGENTS.md, CLAUDE.md, GEMINI.md, COMO INSTALAR..., 00/01 (manual)
```

Limitação: o conector do Drive não consegue mover nem apagar esses itens
(`canMoveItemWithinDrive` e `canTrash` = false). Por isso a consolidação
precisa ser feita no Explorador de Arquivos (G:), com confirmação sua.

## Status em 2026-12-10 (recomeço)

Decisão do dono: o que se perdeu hoje na pasta do Drive foi treino e pode
ser desconsiderado. Daqui para frente, o cérebro é reconstruído a partir
desta base, e as falhas de agora servem de aprendizado.

- Itens que foram para a Lixeira do Drive hoje (≈18:22 UTC): `_memoria`,
  `_MODELO`, `.claude`, `CLAUDE.md`, o `.cowork-mem` do kit, `reuniao`,
  `dashboard` e arquivos dentro deles. Ficam recuperáveis na Lixeira até
  cerca de 2027-01-09. Se o dono mudar de ideia, a restauração é pela
  Lixeira do drive.google.com.
- Ativos: `.obsidian`, `.cowork-mem` da raiz (`memory.db` de 65.536 bytes),
  `Seu Cérebro de I.A/.agents`, `Seu Cérebro de I.A/projetos`, `_arquivo-antigo`,
  `MBA Vingadores/modelo`, `fundacao`, `skills`, `scripts`, e a Lotomania.
- Conexão com o PC: continua indisponível para esta sessão (IdeapadS145 não
  oferece as pastas Cerebro-de-IA e Projetos Claude para sessões na nuvem).
  Portanto, instalação e reconexão do cofre dependem de execução no PC.

## Plano de consolidação (revisado, a partir do recomeço)

Antes do plano antigo, a nova ordem é: (1) reinstalar o checklist abaixo no PC;
(2) recriar o kit em uma única pasta, `Cerebro-de-IA`, sem a subpasta aninhada;
(3) só então registrar memória e skills.

## Plano de consolidação antigo (superado)

1. Mover o conteúdo de `Seu Cérebro de I.A` para a raiz `Cerebro-de-IA`, e
   então apagar a pasta vazia. A raiz vira o cofre único.
2. Comparar os dois `memory.db` (data de modificação e tamanho). Manter o mais
   recente como memória canônica. O outro vai para `_arquivo-antigo`, não é apagado.
3. Comparar `.agents/skills` com `.claude/skills`. Se forem iguais, manter
   `.claude/skills` e arquivar `.agents`.
4. Mover `Lotomania_jogos_2026-12-08.txt` para `_memoria/jogos`.
5. Manter `projetos/MBA Vingadores` como está.
6. Nada é apagado sem sua confirmação.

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

- Obsidian: instalado no PC (confirmado pelo dono em 2026-12-10).
- Confirmar Claude Code CLI e pacotes Python (pandas, openpyxl, duckdb).
- Restauração da Lixeira: `_memoria`, `_MODELO`, `.claude`, `CLAUDE.md`, `reuniao` e `dashboard` voltaram para a pasta original (conferido pelo conector em 2026-12-10).
- Verificar se o cofre está em modo de sincronização "streaming" ou "espelhado".
- Revisar quais skills e plugins não serão usados e podem ser removidos.
- Decidir a fonte da verdade da memória (proposta: cofre Obsidian).
