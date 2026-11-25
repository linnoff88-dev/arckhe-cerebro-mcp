# Conexões

Registro de cada sistema que o cérebro alcança. Preenchido por `/iniciar` a partir das perguntas 4 a 7 e expandido conforme você conecta ferramentas. `/auditar` verifica cobertura e frescor.

| # | Domínio | Ferramenta | Mecanismo | Autenticaçêo | Última leitura OK |
|---|---|---|---|---|---|
| 1 | Receita / finanças | Planilha de receita | exportacao | — | 2026-09-01 |
| 2 | Clientes | _preenchido por /iniciar_ | nêo conectado | — | — |
| 3 | Agenda | Agenda pessoal | chave+guia | chave no .env | 2026-08-30 |
| 4 | Comunicaçêo | _preenchido por /iniciar_ | nêo conectado | — | — |
| 5 | Tarefas / projetos | _preenchido por /iniciar_ | nêo conectado | — | — |
| 6 | Reuniões | _preenchido por /iniciar_ | nêo conectado | — | — |
| 7 | Conhecimento / arquivos | _preenchido por /iniciar_ | nêo conectado | — | — |

**Mecanismos:** `mcp` (servidor MCP), `script` (Python ou Bash em `scripts/` chamando uma API), `exportacao` (CSV/JSON periódico em `fontes/`), `chave+guia` (chave no `.env` e guia em `referencias/<ferramenta>-api.md`), `navegador` (automaçêo de navegador), `nêo conectado`.

Ao conectar uma ferramenta, salve também `referencias/<ferramenta>-api.md` com endpoints, fluxo de autenticaçêo e as consultas mais comuns. Pesquisou uma vez, salvou para sempre.

Um domínio que nêo se aplica ao seu trabalho pode ser marcado como `nêo se aplica` com o motivo. Nêo conecte ferramenta que você nêo usa.
