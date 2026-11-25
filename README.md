# cerebro-mcp

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Servidor **MCP** (Model Context Protocol) que expêÂµe o seu **segundo cêÂ©rebro** ê¢â¬â a pasta de Markdown criada pelo kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) ê¢â¬â como ferramentas para qualquer cliente MCP: **Claude Code, Codex, Claude Desktop, n8n, bots** e scripts.

Um cêÂ©rebro. VêÂ¡rios clientes. Nenhuma cêÂ³pia.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

```
                     ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  Claude Code ê¢ââ¬ê¢ââ¬ê¢âÂ    ê¢ââ              ê¢ââ
  Codex ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢âÂº ê¢ââ  cerebro-mcp ê¢ââ ê¢ââ¬ê¢ââ¬ê¢âÂº ~/meu-cerebro/  (AGENTS.md, contexto/, wiki/, decisoes/ ...)
  Claude Desktopê¢âÂ¤    ê¢ââ   (stdio ou  ê¢ââ
  n8n / bot ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË    ê¢ââ    HTTP)     ê¢ââ
                     ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

## Por quêÂª

O kit astra-2cerebro guarda quem vocêÂª êÂ©, o que faz, suas prioridades, decisêÂµes, projetos e uma wiki interligada ê¢â¬â tudo em arquivos Markdown. Isso funciona muito bem para o agente que abre a pasta. Mas o Codex no terminal, o Claude Desktop no notebook, um fluxo no n8n e um bot no celular nêÂ£o abrem a pasta.

O `cerebro-mcp` resolve isso: sobe um servidor MCP apontado para a pasta e cada cliente passa a ter `cerebro_contexto`, `cerebro_buscar`, `cerebro_ler`, `cerebro_registrar_decisao` e as demais ferramentas. O cêÂ©rebro continua sendo sêÂ³ arquivos; quem muda êÂ© quem consegue lêÂª-los.

## InstalaêÂ§êÂ£o em 1 minuto

Precisa de Node.js 20 ou superior.

```bash
git clone https://github.com/linnoff88-dev/cerebro-mcp.git
cd cerebro-mcp
npm install
npm test                      # 42 testes contra a fixture em test/fixture

# aponte para o seu cêÂ©rebro e teste por stdio
CEREBRO_DIR=~/meu-cerebro node scripts/teste-stdio.mjs ~/meu-cerebro
```

Registrar no **Claude Code** (uma linha):

```bash
claude mcp add cerebro -e CEREBRO_DIR=/caminho/do/cerebro -- node /caminho/cerebro-mcp/bin/cerebro-mcp.mjs
```

Codex, Claude Desktop, `.mcp.json` do projeto e modo HTTP: veja **[INSTALAR.md](INSTALAR.md)**.

## Como funciona

```bash
cerebro-mcp [--dir <pasta>] [--escrita] [--http <porta>] [--host <ip>]
```

| ConfiguraêÂ§êÂ£o | Como | PadrêÂ£o |
|---|---|---|
| Pasta do cêÂ©rebro | `--dir <pasta>` ou `CEREBRO_DIR` | pasta atual, se tiver `AGENTS.md` ou `CLAUDE.md`; senêÂ£o erro claro |
| Escrita | `--escrita` ou `CEREBRO_ESCRITA=1` | desligada (somente leitura) |
| Transporte | `--http <porta>` | stdio |
| EndereêÂ§o HTTP | `--host <ip>` | `127.0.0.1` |

Sem `--http` o servidor fala MCP por **stdio** ê¢â¬â êÂ© o que Claude Code, Codex e Claude Desktop usam. Com `--http` ele sobe um endpoint **Streamable HTTP** (`POST /mcp`, sem sessêÂ£o) para n8n, bots e scripts na mesma mêÂ¡quina.

## Ferramentas

| Ferramenta | O que faz | Escrita? |
|---|---|---|
| `cerebro_contexto()` | `contexto/sobre-mim.md` + `sobre-o-trabalho.md` + `prioridades.md`, concatenados com os caminhos | nêÂ£o |
| `cerebro_prioridades()` | SêÂ³ `contexto/prioridades.md` | nêÂ£o |
| `cerebro_rotas()` | A seêÂ§êÂ£o "Mapa de rotas" do `AGENTS.md` (ou `CLAUDE.md`) | nêÂ£o |
| `cerebro_buscar(consulta, limite?)` | Busca por termos em todos os `.md` (têÂ­tulo > caminho > wikilinks > frontmatter > corpo), com trecho | nêÂ£o |
| `cerebro_ler(caminho)` | ConteêÂºdo de um arquivo (ou listagem de uma pasta) dentro do cêÂ©rebro | nêÂ£o |
| `cerebro_wiki_indice()` | `wiki/index.md` | nêÂ£o |
| `cerebro_wiki_pagina(slug)` | PêÂ¡gina da wiki pelo slug, em `entidades/`, `conceitos/` ou `fontes/` | nêÂ£o |
| `cerebro_projetos()` | Cada `projetos/<nome>/README.md` com a linha de estado | nêÂ£o |
| `cerebro_conexoes()` | A tabela de `conexoes.md` | nêÂ£o |
| `cerebro_rotinas(limite?)` | Rotinas ativas e êÂºltimas execuêÂ§êÂµes de `rotinas/registro.md` | nêÂ£o |
| `cerebro_registrar_decisao(titulo, decisao, porque, alternativas?, responsavel?)` | Acrescenta entrada datada em `decisoes/registro.md` | **sim** |
| `cerebro_adicionar_fonte(nome, conteudo)` | Grava `fontes/AAAA-MM-DD-<slug>.md` sem sobrescrever | **sim** |
| `cerebro_registrar_execucao(id, resultado, saida?, observacao?)` | Nova linha no topo do "Registro de execuêÂ§êÂµes" | **sim** |

As trêÂªs de escrita sêÂ³ aparecem quando o servidor sobe com `--escrita`. Detalhes, parêÂ¢metros e exemplos de retorno: **[docs/ferramentas.md](docs/ferramentas.md)**.

AlêÂ©m das ferramentas, cada `.md` êÂ© exposto como **recurso** `cerebro://<caminho>` (por exemplo `cerebro://wiki/entidades/empresa-x.md`), para clientes que preferem "anexar" uma nota.

## Exemplos de conversa

Com o servidor registrado, o agente decide sozinho quando chamar cada ferramenta.

> **VocêÂª:** Quais sêÂ£o as minhas prioridades deste trimestre?
> **Agente:** *(chama `cerebro_prioridades`)* TrêÂªs, segundo `contexto/prioridades.md`: entregar a fase 2 do Projeto Alfa atêÂ© o fim de outubro, lanêÂ§ar o site novo e reduzir o relatêÂ³rio semanal de 4 horas para 1.

> **VocêÂª:** Por que decidimos fazer o site em gerador estêÂ¡tico?
> **Agente:** *(chama `cerebro_buscar("site estêÂ¡tico")`, depois `cerebro_ler("decisoes/registro.md")`)* Em 2026-08-20 vocêÂª registrou: custo zero e pouca manutenêÂ§êÂ£o; mudaria de ideia se precisasse de êÂ¡rea logada.

> **VocêÂª:** Registra que vamos aceitar a fase 2 com prazo em outubro.
> **Agente:** *(servidor com `--escrita`; chama `cerebro_registrar_decisao`)* Registrado em `decisoes/registro.md` com a data de hoje. Quer que eu anote as alternativas consideradas?

> **VocêÂª:** O que a Empresa X pediu na êÂºltima reuniêÂ£o?
> **Agente:** *(chama `cerebro_wiki_pagina("empresa-x")`, segue os links para a fonte)* Aprovou o escopo da fase 2 e ficou de definir quem valida os relatêÂ³rios semanais.

## SeguranêÂ§a

- **Leitura por padrêÂ£o.** Sem `--escrita`, as ferramentas de escrita nem sêÂ£o registradas ê¢â¬â o cliente nêÂ£o as vêÂª. E mesmo com elas registradas, o nêÂºcleo confere a flag de novo antes de gravar.
- **SêÂ³ dentro da pasta.** Todo caminho passa por `caminhoSeguro`: resolve, confere o prefixo, segue symlinks e confere de novo. `../`, caminhos absolutos de fora e links apontando para fora sêÂ£o recusados.
- **`.env`, `.git` e `node_modules` sêÂ£o invisêÂ­veis**, mesmo para leitura.
- **HTTP sêÂ³ em `127.0.0.1`** por padrêÂ£o, sem autenticaêÂ§êÂ£o. Se expor em outra interface, coloque um proxy com autenticaêÂ§êÂ£o na frente ê¢â¬â e lembre que um cêÂ©rebro contêÂ©m dados pessoais.
- **Nada sai da mêÂ¡quina.** O servidor nêÂ£o faz requisiêÂ§êÂµes externas.

Detalhes em **[docs/seguranca.md](docs/seguranca.md)**.

## Testes

```bash
npm test            # node --test: nêÂºcleo, escrita e servidor (cliente MCP em memêÂ³ria)
npm run teste:stdio # sobe o binêÂ¡rio de verdade e conversa em JSON-RPC por stdio
npm run teste:http  # sobe --http em porta livre e faz as chamadas que um n8n faria
```

Resultado real da fumaêÂ§a por stdio (`node scripts/teste-stdio.mjs`, contra `test/fixture`):

```
[servidor] [cerebro-mcp] pronto por stdio ê¢â¬â cêÂ©rebro em .../test/fixture (escrita desligada)
OK  initialize ê¢â â servidor cerebro-mcp 1.0.0 (protocolo 2025-06-18)
OK  tools/list ê¢â â 10 ferramentas: cerebro_contexto, cerebro_prioridades, cerebro_rotas, cerebro_buscar, cerebro_ler, cerebro_projetos, cerebro_conexoes, cerebro_rotinas, cerebro_wiki_indice, cerebro_wiki_pagina
OK  tools/call cerebro_buscar ê¢â â 2 resultado(s) para "empresa x":
OK  tools/call cerebro_rotas ê¢â â seêÂ§êÂ£o encontrada
OK  tools/call cerebro_ler ../../etc/passwd ê¢â â isError (Erro: Acesso negado: "../../etc/passwd" estêÂ¡ fora do cêÂ©rebro.)
OK  resources/list ê¢â â 27 recursos cerebro://
```

Com `--escrita`, o `tools/list` devolve 13 ferramentas (as 10 acima mais `cerebro_registrar_decisao`, `cerebro_adicionar_fonte` e `cerebro_registrar_execucao`). O `npm test` cobre: busca (relevêÂ¢ncia, acentos, wikilinks, pastas ignoradas), leitura com bloqueio de traversal/symlink/`.env`, extraêÂ§êÂ£o de rotas e prioridades, projetos, conexêÂµes, rotinas, wiki, recursos, escrita bloqueada sem `--escrita` e funcionando com ela (em cêÂ³pia temporêÂ¡ria da fixture).

## DocumentaêÂ§êÂ£o

- [INSTALAR.md](INSTALAR.md) ê¢â¬â Claude Code, Codex, Claude Desktop, `.mcp.json`, HTTP, e instruêÂ§êÂµes para um agente instalar sozinho.
- [docs/arquitetura.md](docs/arquitetura.md) ê¢â¬â como o cêÂ³digo estêÂ¡ organizado.
- [docs/ferramentas.md](docs/ferramentas.md) ê¢â¬â cada ferramenta com parêÂ¢metros, retorno e exemplo.
- [docs/seguranca.md](docs/seguranca.md) ê¢â¬â o que êÂ© bloqueado e por quêÂª.
- [docs/exemplos.md](docs/exemplos.md) ê¢â¬â n8n, bot e site chamando o servidor em modo HTTP.
- [docs/faq.md](docs/faq.md) ê¢â¬â perguntas frequentes.

## FAQ curta

**Preciso do kit astra-2cerebro?** O servidor lêÂª a estrutura que o kit cria. Qualquer pasta com `AGENTS.md` ou `CLAUDE.md` sobe, mas as ferramentas de contexto, wiki e rotinas esperam os arquivos do kit.

**Posso apontar dois clientes para o mesmo cêÂ©rebro?** Sim. Cada cliente sobe o prêÂ³prio processo do servidor; todos leem a mesma pasta. Escrita simultêÂ¢nea êÂ© rara e as trêÂªs operaêÂ§êÂµes sêÂ³ acrescentam texto.

**O servidor indexa em algum lugar?** NêÂ£o. A busca varre os `.md` a cada chamada. Para cêÂ©rebros com centenas de notas êÂ© instantêÂ¢neo; para milhares ainda êÂ© aceitêÂ¡vel.

**Funciona no Windows?** Sim, com Node 20+. Nos exemplos, troque os caminhos.

Mais em [docs/faq.md](docs/faq.md).

## CrêÂ©ditos e licenêÂ§a

ConstruêÂ­do para o kit **[astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)** ê¢â¬â a estrutura de pastas, o formato das decisêÂµes, rotinas, conexêÂµes e wiki vêÂªm de lêÂ¡. Usa o SDK oficial `@modelcontextprotocol/sdk`.

MIT ê¢â¬â Copyright (c) 2026 linnoff88-dev.

---

Projeto adaptado da comunidade ARCKHê TDS - ARCKHÉe