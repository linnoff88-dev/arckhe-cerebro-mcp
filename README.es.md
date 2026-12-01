ï»¿# cerebro-mcp

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

Servidor **MCP** (Model Context Protocol) que expone tu **segundo cerebro** ê¢â¬â la carpeta Markdown creada por el kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) ê¢â¬â como herramientas para cualquier cliente MCP: **Claude Code, Codex, Claude Desktop, n8n, bots** y scripts.

Un cerebro. Varios clientes. Ninguna copia.

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-cerebro-mcp/

```
                     ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  Claude Code ê¢ââ¬ê¢ââ¬ê¢âÂ    ê¢ââ              ê¢ââ
  Codex ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¼ê¢ââ¬ê¢ââ¬ê¢âÂº ê¢ââ  cerebro-mcp ê¢ââ ê¢ââ¬ê¢ââ¬ê¢âÂº ~/meu-cerebro/  (AGENTS.md, contexto/, wiki/, decisoes/ ...)
  Claude Desktopê¢âÂ¤    ê¢ââ   (stdio ou  ê¢ââ
  n8n / bot ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË    ê¢ââ    HTTP)     ê¢ââ
                     ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
```

## Por quêÂ©

El kit astra-2cerebro guarda quiêÂ©n eres, quêÂ© haces, tus prioridades, decisiones, proyectos y una wiki interconectada ê¢â¬â todo en archivos Markdown. Esto funciona muy bien para el agente que abre la carpeta. Pero Codex en la terminal, Claude Desktop en la laptop, un flujo en n8n y un bot en el celular no abren la carpeta.

`cerebro-mcp` resuelve esto: inicia un servidor MCP apuntado a la carpeta y cada cliente pasa a tener `cerebro_contexto`, `cerebro_buscar`, `cerebro_ler`, `cerebro_registrar_decisao` y las demêÂ¡s herramientas. El cerebro sigue siendo solo archivos; lo que cambia es quiêÂ©n puede leerlos.

## InstalaciêÂ³n en 1 minuto

Necesitas Node.js 20 o superior.

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-mcp.git
cd cerebro-mcp
npm install
npm test                      # 42 testes contra a fixture em test/fixture

# aponte para o seu cêÂ©rebro e teste por stdio
CEREBRO_DIR=~/meu-cerebro node scripts/teste-stdio.mjs ~/meu-cerebro
```

Registrar en **Claude Code** (una lêÂ­nea):

```bash
claude mcp add cerebro -e CEREBRO_DIR=/caminho/do/cerebro -- node /caminho/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs
```

Codex, Claude Desktop, `.mcp.json` del proyecto y modo HTTP: consulta **[INSTALAR.md](INSTALAR.md)**.

## CêÂ³mo funciona

```bash
cerebro-mcp [--dir <pasta>] [--escrita] [--http <porta>] [--host <ip>]
```

| ConfiguraciêÂ³n | CêÂ³mo | Predeterminado |
|---|---|---|
| Carpeta del cerebro | `--dir <pasta>` o `CEREBRO_DIR` | carpeta actual, si tiene `AGENTS.md` o `CLAUDE.md`; de lo contrario, error claro |
| Escritura | `--escrita` o `CEREBRO_ESCRITA=1` | desactivada (solo lectura) |
| Transporte | `--http <porta>` | stdio |
| DirecciêÂ³n HTTP | `--host <ip>` | `127.0.0.1` |

Sin `--http`, el servidor se comunica mediante MCP por **stdio** ê¢â¬â es lo que usan Claude Code, Codex y Claude Desktop. Con `--http`, inicia un endpoint **Streamable HTTP** (`POST /mcp`, sin sesiêÂ³n) para n8n, bots y scripts en la misma mêÂ¡quina.

## Herramientas

| Herramienta | QuêÂ© hace | êÂ¿Escritura? |
|---|---|---|
| `cerebro_contexto()` | `contexto/sobre-mim.md` + `sobre-o-trabalho.md` + `prioridades.md`, concatenados con las rutas | no |
| `cerebro_prioridades()` | Solo `contexto/prioridades.md` | no |
| `cerebro_rotas()` | La secciêÂ³n "Mapa de rotas" de `AGENTS.md` (o `CLAUDE.md`) | no |
| `cerebro_buscar(consulta, limite?)` | Busca têÂ©rminos en todos los `.md` (têÂ­tulo > ruta > wikilinks > frontmatter > cuerpo), con fragmento | no |
| `cerebro_ler(caminho)` | Contenido de un archivo (o listado de una carpeta) dentro del cerebro | no |
| `cerebro_wiki_indice()` | `wiki/index.md` | no |
| `cerebro_wiki_pagina(slug)` | PêÂ¡gina de la wiki por slug, en `entidades/`, `conceitos/` o `fontes/` | no |
| `cerebro_projetos()` | Cada `projetos/<nome>/README.md` con la lêÂ­nea de estado | no |
| `cerebro_conexoes()` | La tabla de `conexoes.md` | no |
| `cerebro_rotinas(limite?)` | Rutinas activas y êÂºltimas ejecuciones de `rotinas/registro.md` | no |
| `cerebro_registrar_decisao(titulo, decisao, porque, alternativas?, responsavel?)` | Agrega una entrada fechada en `decisoes/registro.md` | **sêÂ­** |
| `cerebro_adicionar_fonte(nome, conteudo)` | Escribe `fontes/AAAA-MM-DD-<slug>.md` sin sobrescribir | **sêÂ­** |
| `cerebro_registrar_execucao(id, resultado, saida?, observacao?)` | Nueva lêÂ­nea al inicio de "Registro de execuêÂ§êÂµes" | **sêÂ­** |

Las tres herramientas de escritura solo aparecen cuando el servidor se inicia con `--escrita`. Detalles, parêÂ¡metros y ejemplos de retorno: **[docs/ferramentas.md](docs/ferramentas.md)**.

AdemêÂ¡s de las herramientas, cada `.md` se expone como **recurso** `cerebro://<caminho>` (por ejemplo, `cerebro://wiki/entidades/empresa-x.md`), para los clientes que prefieren "adjuntar" una nota.

## Ejemplos de conversaciêÂ³n

Con el servidor registrado, el agente decide por sêÂ­ solo cuêÂ¡ndo llamar a cada herramienta.

> **TêÂº:** êÂ¿CuêÂ¡les son mis prioridades de este trimestre?
> **Agente:** *(llama a `cerebro_prioridades`)* Tres, segêÂºn `contexto/prioridades.md`: entregar la fase 2 del Proyecto Alfa para finales de octubre, lanzar el sitio nuevo y reducir el informe semanal de 4 horas a 1.

> **TêÂº:** êÂ¿Por quêÂ© decidimos hacer el sitio con un generador estêÂ¡tico?
> **Agente:** *(llama a `cerebro_buscar("site estêÂ¡tico")` y luego a `cerebro_ler("decisoes/registro.md")`)* El 2026-08-20 registraste: costo cero y poco mantenimiento; cambiarêÂ­as de opiniêÂ³n si necesitaras un êÂ¡rea con inicio de sesiêÂ³n.

> **TêÂº:** Registra que aceptaremos la fase 2 con plazo en octubre.
> **Agente:** *(servidor con `--escrita`; llama a `cerebro_registrar_decisao`)* Registrado en `decisoes/registro.md` con la fecha de hoy. êÂ¿Quieres que anote las alternativas consideradas?

> **TêÂº:** êÂ¿QuêÂ© pidiêÂ³ la Empresa X en la êÂºltima reuniêÂ³n?
> **Agente:** *(llama a `cerebro_wiki_pagina("empresa-x")` y sigue los enlaces a la fuente)* AprobêÂ³ el alcance de la fase 2 y quedêÂ³ de definir quiêÂ©n valida los informes semanales.

## Seguridad

- **Lectura predeterminada.** Sin `--escrita`, las herramientas de escritura ni siquiera se registran: el cliente no las ve. E incluso cuando estêÂ¡n registradas, el nêÂºcleo vuelve a verificar la bandera antes de escribir.
- **Solo dentro de la carpeta.** Todas las rutas pasan por `caminhoSeguro`: las resuelve, verifica el prefijo, sigue los symlinks y vuelve a verificar. Se rechazan `../`, las rutas absolutas externas y los enlaces que apuntan hacia afuera.
- **`.env`, `.git` y `node_modules` son invisibles**, incluso para lectura.
- **HTTP solo en `127.0.0.1`** de forma predeterminada, sin autenticaciêÂ³n. Si lo expones en otra interfaz, coloca un proxy con autenticaciêÂ³n delante ê¢â¬â y recuerda que un cerebro contiene datos personales.
- **Nada sale de la mêÂ¡quina.** El servidor no realiza solicitudes externas.

MêÂ¡s detalles en **[docs/seguranca.md](docs/seguranca.md)**.

## Pruebas

```bash
npm test            # node --test: nêÂºcleo, escritura y servidor (cliente MCP en memoria)
npm run teste:stdio # inicia el binario real y se comunica por JSON-RPC mediante stdio
npm run teste:http  # inicia --http en un puerto libre y hace las llamadas que harêÂ­a n8n
```

Resultado real de la prueba de humo por stdio (`node scripts/teste-stdio.mjs`, contra `test/fixture`):

```
[servidor] [cerebro-mcp] listo por stdio ê¢â¬â cerebro en .../test/fixture (escritura desactivada)
OK  initialize ê¢â â servidor cerebro-mcp 1.0.0 (protocolo 2025-06-18)
OK  tools/list ê¢â â 10 herramientas: cerebro_contexto, cerebro_prioridades, cerebro_rotas, cerebro_buscar, cerebro_ler, cerebro_projetos, cerebro_conexoes, cerebro_rotinas, cerebro_wiki_indice, cerebro_wiki_pagina
OK  tools/call cerebro_buscar ê¢â â 2 resultado(s) para "empresa x":
OK  tools/call cerebro_rotas ê¢â â secciêÂ³n encontrada
OK  tools/call cerebro_ler ../../etc/passwd ê¢â â isError (Erro: Acesso negado: "../../etc/passwd" estêÂ¡ fora do cêÂ©rebro.)
OK  resources/list ê¢â â 27 recursos cerebro://
```

Con `--escrita`, `tools/list` devuelve 13 herramientas (las 10 anteriores mêÂ¡s `cerebro_registrar_decisao`, `cerebro_adicionar_fonte` y `cerebro_registrar_execucao`). `npm test` cubre: bêÂºsqueda (relevancia, acentos, wikilinks, carpetas ignoradas), lectura con bloqueo de traversal/symlink/`.env`, extracciêÂ³n de rutas y prioridades, proyectos, conexiones, rutinas, wiki, recursos, escritura bloqueada sin `--escrita` y funcional con ella (en una copia temporal de la fixture).

## DocumentaciêÂ³n

- [INSTALAR.md](INSTALAR.md) ê¢â¬â Claude Code, Codex, Claude Desktop, `.mcp.json`, HTTP e instrucciones para que un agente lo instale por su cuenta.
- [docs/arquitetura.md](docs/arquitetura.md) ê¢â¬â cêÂ³mo estêÂ¡ organizado el cêÂ³digo.
- [docs/ferramentas.md](docs/ferramentas.md) ê¢â¬â cada herramienta con parêÂ¡metros, retorno y ejemplo.
- [docs/seguranca.md](docs/seguranca.md) ê¢â¬â quêÂ© se bloquea y por quêÂ©.
- [docs/exemplos.md](docs/exemplos.md) ê¢â¬â n8n, bot y sitio que llaman al servidor en modo HTTP.
- [docs/faq.md](docs/faq.md) ê¢â¬â preguntas frecuentes.

## FAQ breve

**êÂ¿Necesito el kit astra-2cerebro?** El servidor lee la estructura que crea el kit. Se inicia con cualquier carpeta que tenga `AGENTS.md` o `CLAUDE.md`, pero las herramientas de contexto, wiki y rutinas esperan los archivos del kit.

**êÂ¿Puedo apuntar dos clientes al mismo cerebro?** SêÂ­. Cada cliente inicia su propio proceso del servidor; todos leen la misma carpeta. La escritura simultêÂ¡nea es rara y las tres operaciones solo agregan texto.

**êÂ¿El servidor indexa en algêÂºn lugar?** No. La bêÂºsqueda recorre los `.md` en cada llamada. Es instantêÂ¡nea para cerebros con cientos de notas; para miles sigue siendo aceptable.

**êÂ¿Funciona en Windows?** SêÂ­, con Node 20+. En los ejemplos, cambia las rutas.

MêÂ¡s informaciêÂ³n en [docs/faq.md](docs/faq.md).

## CrêÂ©ditos y licencia

Creado para el kit **[astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro)** ê¢â¬â la estructura de carpetas y los formatos de decisiones, rutinas, conexiones y wiki vienen de allêÂ­. Usa el SDK oficial `@modelcontextprotocol/sdk`.

MIT ê¢â¬â Copyright (c) 2026 linnoff88-dev.
