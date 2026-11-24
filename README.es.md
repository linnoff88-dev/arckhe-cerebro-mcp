# cerebro-mcp

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

Servidor **MCP** (Model Context Protocol) que expone tu **segundo cerebro** â€” la carpeta Markdown creada por el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) â€” como herramientas para cualquier cliente MCP: **Claude Code, Codex, Claude Desktop, n8n, bots** y scripts.

Un cerebro. Varios clientes. Ninguna copia.

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

```
                     â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
  Claude Code â”€â”€â”    â”‚              â”‚
  Codex â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â–º â”‚  cerebro-mcp â”‚ â”€â”€â–º ~/meu-cerebro/  (AGENTS.md, contexto/, wiki/, decisoes/ ...)
  Claude Desktopâ”¤    â”‚   (stdio ou  â”‚
  n8n / bot â”€â”€â”€â”€â”˜    â”‚    HTTP)     â”‚
                     â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## Por quÃ©

El kit astra-2cerebro guarda quiÃ©n eres, quÃ© haces, tus prioridades, decisiones, proyectos y una wiki interconectada â€” todo en archivos Markdown. Esto funciona muy bien para el agente que abre la carpeta. Pero Codex en la terminal, Claude Desktop en la laptop, un flujo en n8n y un bot en el celular no abren la carpeta.

`cerebro-mcp` resuelve esto: inicia un servidor MCP apuntado a la carpeta y cada cliente pasa a tener `cerebro_contexto`, `cerebro_buscar`, `cerebro_ler`, `cerebro_registrar_decisao` y las demÃ¡s herramientas. El cerebro sigue siendo solo archivos; lo que cambia es quiÃ©n puede leerlos.

## InstalaciÃ³n en 1 minuto

Necesitas Node.js 20 o superior.

```bash
git clone https://github.com/linnoff88-dev/cerebro-mcp.git
cd cerebro-mcp
npm install
npm test                      # 42 testes contra a fixture em test/fixture

# aponte para o seu cÃ©rebro e teste por stdio
CEREBRO_DIR=~/meu-cerebro node scripts/teste-stdio.mjs ~/meu-cerebro
```

Registrar en **Claude Code** (una lÃ­nea):

```bash
claude mcp add cerebro -e CEREBRO_DIR=/caminho/do/cerebro -- node /caminho/cerebro-mcp/bin/cerebro-mcp.mjs
```

Codex, Claude Desktop, `.mcp.json` del proyecto y modo HTTP: consulta **[INSTALAR.md](INSTALAR.md)**.

## CÃ³mo funciona

```bash
cerebro-mcp [--dir <pasta>] [--escrita] [--http <porta>] [--host <ip>]
```

| ConfiguraciÃ³n | CÃ³mo | Predeterminado |
|---|---|---|
| Carpeta del cerebro | `--dir <pasta>` o `CEREBRO_DIR` | carpeta actual, si tiene `AGENTS.md` o `CLAUDE.md`; de lo contrario, error claro |
| Escritura | `--escrita` o `CEREBRO_ESCRITA=1` | desactivada (solo lectura) |
| Transporte | `--http <porta>` | stdio |
| DirecciÃ³n HTTP | `--host <ip>` | `127.0.0.1` |

Sin `--http`, el servidor se comunica mediante MCP por **stdio** â€” es lo que usan Claude Code, Codex y Claude Desktop. Con `--http`, inicia un endpoint **Streamable HTTP** (`POST /mcp`, sin sesiÃ³n) para n8n, bots y scripts en la misma mÃ¡quina.

## Herramientas

| Herramienta | QuÃ© hace | Â¿Escritura? |
|---|---|---|
| `cerebro_contexto()` | `contexto/sobre-mim.md` + `sobre-o-trabalho.md` + `prioridades.md`, concatenados con las rutas | no |
| `cerebro_prioridades()` | Solo `contexto/prioridades.md` | no |
| `cerebro_rotas()` | La secciÃ³n "Mapa de rotas" de `AGENTS.md` (o `CLAUDE.md`) | no |
| `cerebro_buscar(consulta, limite?)` | Busca tÃ©rminos en todos los `.md` (tÃ­tulo > ruta > wikilinks > frontmatter > cuerpo), con fragmento | no |
| `cerebro_ler(caminho)` | Contenido de un archivo (o listado de una carpeta) dentro del cerebro | no |
| `cerebro_wiki_indice()` | `wiki/index.md` | no |
| `cerebro_wiki_pagina(slug)` | PÃ¡gina de la wiki por slug, en `entidades/`, `conceitos/` o `fontes/` | no |
| `cerebro_projetos()` | Cada `projetos/<nome>/README.md` con la lÃ­nea de estado | no |
| `cerebro_conexoes()` | La tabla de `conexoes.md` | no |
| `cerebro_rotinas(limite?)` | Rutinas activas y Ãºltimas ejecuciones de `rotinas/registro.md` | no |
| `cerebro_registrar_decisao(titulo, decisao, porque, alternativas?, responsavel?)` | Agrega una entrada fechada en `decisoes/registro.md` | **sÃ­** |
| `cerebro_adicionar_fonte(nome, conteudo)` | Escribe `fontes/AAAA-MM-DD-<slug>.md` sin sobrescribir | **sÃ­** |
| `cerebro_registrar_execucao(id, resultado, saida?, observacao?)` | Nueva lÃ­nea al inicio de "Registro de execuÃ§Ãµes" | **sÃ­** |

Las tres herramientas de escritura solo aparecen cuando el servidor se inicia con `--escrita`. Detalles, parÃ¡metros y ejemplos de retorno: **[docs/ferramentas.md](docs/ferramentas.md)**.

AdemÃ¡s de las herramientas, cada `.md` se expone como **recurso** `cerebro://<caminho>` (por ejemplo, `cerebro://wiki/entidades/empresa-x.md`), para los clientes que prefieren "adjuntar" una nota.

## Ejemplos de conversaciÃ³n

Con el servidor registrado, el agente decide por sÃ­ solo cuÃ¡ndo llamar a cada herramienta.

> **TÃº:** Â¿CuÃ¡les son mis prioridades de este trimestre?
> **Agente:** *(llama a `cerebro_prioridades`)* Tres, segÃºn `contexto/prioridades.md`: entregar la fase 2 del Proyecto Alfa para finales de octubre, lanzar el sitio nuevo y reducir el informe semanal de 4 horas a 1.

> **TÃº:** Â¿Por quÃ© decidimos hacer el sitio con un generador estÃ¡tico?
> **Agente:** *(llama a `cerebro_buscar("site estÃ¡tico")` y luego a `cerebro_ler("decisoes/registro.md")`)* El 2026-08-20 registraste: costo cero y poco mantenimiento; cambiarÃ­as de opiniÃ³n si necesitaras un Ã¡rea con inicio de sesiÃ³n.

> **TÃº:** Registra que aceptaremos la fase 2 con plazo en octubre.
> **Agente:** *(servidor con `--escrita`; llama a `cerebro_registrar_decisao`)* Registrado en `decisoes/registro.md` con la fecha de hoy. Â¿Quieres que anote las alternativas consideradas?

> **TÃº:** Â¿QuÃ© pidiÃ³ la Empresa X en la Ãºltima reuniÃ³n?
> **Agente:** *(llama a `cerebro_wiki_pagina("empresa-x")` y sigue los enlaces a la fuente)* AprobÃ³ el alcance de la fase 2 y quedÃ³ de definir quiÃ©n valida los informes semanales.

## Seguridad

- **Lectura predeterminada.** Sin `--escrita`, las herramientas de escritura ni siquiera se registran: el cliente no las ve. E incluso cuando estÃ¡n registradas, el nÃºcleo vuelve a verificar la bandera antes de escribir.
- **Solo dentro de la carpeta.** Todas las rutas pasan por `caminhoSeguro`: las resuelve, verifica el prefijo, sigue los symlinks y vuelve a verificar. Se rechazan `../`, las rutas absolutas externas y los enlaces que apuntan hacia afuera.
- **`.env`, `.git` y `node_modules` son invisibles**, incluso para lectura.
- **HTTP solo en `127.0.0.1`** de forma predeterminada, sin autenticaciÃ³n. Si lo expones en otra interfaz, coloca un proxy con autenticaciÃ³n delante â€” y recuerda que un cerebro contiene datos personales.
- **Nada sale de la mÃ¡quina.** El servidor no realiza solicitudes externas.

MÃ¡s detalles en **[docs/seguranca.md](docs/seguranca.md)**.

## Pruebas

```bash
npm test            # node --test: nÃºcleo, escritura y servidor (cliente MCP en memoria)
npm run teste:stdio # inicia el binario real y se comunica por JSON-RPC mediante stdio
npm run teste:http  # inicia --http en un puerto libre y hace las llamadas que harÃ­a n8n
```

Resultado real de la prueba de humo por stdio (`node scripts/teste-stdio.mjs`, contra `test/fixture`):

```
[servidor] [cerebro-mcp] listo por stdio â€” cerebro en .../test/fixture (escritura desactivada)
OK  initialize â†’ servidor cerebro-mcp 1.0.0 (protocolo 2025-06-18)
OK  tools/list â†’ 10 herramientas: cerebro_contexto, cerebro_prioridades, cerebro_rotas, cerebro_buscar, cerebro_ler, cerebro_projetos, cerebro_conexoes, cerebro_rotinas, cerebro_wiki_indice, cerebro_wiki_pagina
OK  tools/call cerebro_buscar â†’ 2 resultado(s) para "empresa x":
OK  tools/call cerebro_rotas â†’ secciÃ³n encontrada
OK  tools/call cerebro_ler ../../etc/passwd â†’ isError (Erro: Acesso negado: "../../etc/passwd" estÃ¡ fora do cÃ©rebro.)
OK  resources/list â†’ 27 recursos cerebro://
```

Con `--escrita`, `tools/list` devuelve 13 herramientas (las 10 anteriores mÃ¡s `cerebro_registrar_decisao`, `cerebro_adicionar_fonte` y `cerebro_registrar_execucao`). `npm test` cubre: bÃºsqueda (relevancia, acentos, wikilinks, carpetas ignoradas), lectura con bloqueo de traversal/symlink/`.env`, extracciÃ³n de rutas y prioridades, proyectos, conexiones, rutinas, wiki, recursos, escritura bloqueada sin `--escrita` y funcional con ella (en una copia temporal de la fixture).

## DocumentaciÃ³n

- [INSTALAR.md](INSTALAR.md) â€” Claude Code, Codex, Claude Desktop, `.mcp.json`, HTTP e instrucciones para que un agente lo instale por su cuenta.
- [docs/arquitetura.md](docs/arquitetura.md) â€” cÃ³mo estÃ¡ organizado el cÃ³digo.
- [docs/ferramentas.md](docs/ferramentas.md) â€” cada herramienta con parÃ¡metros, retorno y ejemplo.
- [docs/seguranca.md](docs/seguranca.md) â€” quÃ© se bloquea y por quÃ©.
- [docs/exemplos.md](docs/exemplos.md) â€” n8n, bot y sitio que llaman al servidor en modo HTTP.
- [docs/faq.md](docs/faq.md) â€” preguntas frecuentes.

## FAQ breve

**Â¿Necesito el kit astra-2cerebro?** El servidor lee la estructura que crea el kit. Se inicia con cualquier carpeta que tenga `AGENTS.md` o `CLAUDE.md`, pero las herramientas de contexto, wiki y rutinas esperan los archivos del kit.

**Â¿Puedo apuntar dos clientes al mismo cerebro?** SÃ­. Cada cliente inicia su propio proceso del servidor; todos leen la misma carpeta. La escritura simultÃ¡nea es rara y las tres operaciones solo agregan texto.

**Â¿El servidor indexa en algÃºn lugar?** No. La bÃºsqueda recorre los `.md` en cada llamada. Es instantÃ¡nea para cerebros con cientos de notas; para miles sigue siendo aceptable.

**Â¿Funciona en Windows?** SÃ­, con Node 20+. En los ejemplos, cambia las rutas.

MÃ¡s informaciÃ³n en [docs/faq.md](docs/faq.md).

## CrÃ©ditos y licencia

Creado para el kit **[astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)** â€” la estructura de carpetas y los formatos de decisiones, rutinas, conexiones y wiki vienen de allÃ­. Usa el SDK oficial `@modelcontextprotocol/sdk`.

MIT â€” Copyright (c) 2026 linnoff88-dev.
