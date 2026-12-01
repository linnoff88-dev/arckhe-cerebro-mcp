ï»¿# Instalar o cerebro-mcp

Passo a passo para cada cliente. Em todos os casos vocêÂª precisa de:

1. **Node.js 20 ou superior** (`node --version`).
2. **Um cêÂ©rebro** criado pelo kit [astra-2cerebro](https://github.com/linnoff88-dev/astra-2cerebro) ê¢â¬â uma pasta com `AGENTS.md`/`CLAUDE.md`, `contexto/`, `wiki/`, `decisoes/` etc. Nos exemplos ela êÂ© `/home/voce/meu-cerebro`.
3. **Este repositêÂ³rio clonado** com as dependêÂªncias instaladas. Nos exemplos ele êÂ© `/home/voce/cerebro-mcp`.

```bash
git clone https://github.com/linnoff88-dev/arckhe-cerebro-mcp.git /home/voce/cerebro-mcp
cd /home/voce/cerebro-mcp
npm install
npm test
```

Teste rêÂ¡pido apontando para o seu cêÂ©rebro (nêÂ£o precisa de cliente nenhum):

```bash
node scripts/teste-stdio.mjs /home/voce/meu-cerebro
```

Se aparecer `OK initialize`, `OK tools/list ê¢â â 10 ferramentas` e os demais `OK`, estêÂ¡ pronto.

> **Escrita.** Todos os exemplos abaixo sobem o servidor **somente leitura**. Para liberar `cerebro_registrar_decisao`, `cerebro_adicionar_fonte` e `cerebro_registrar_execucao`, acrescente o argumento `--escrita` (ou a variêÂ¡vel `CEREBRO_ESCRITA=1`) na configuraêÂ§êÂ£o do cliente.

---

## Claude Code

### OpêÂ§êÂ£o A ê¢â¬â comando `claude mcp add` (escopo do usuêÂ¡rio)

```bash
claude mcp add cerebro -e CEREBRO_DIR=/home/voce/meu-cerebro -- node /home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs
```

Com escrita:

```bash
claude mcp add cerebro -e CEREBRO_DIR=/home/voce/meu-cerebro -- node /home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs --escrita
```

Conferir e remover:

```bash
claude mcp list
claude mcp get cerebro
claude mcp remove cerebro
```

Dentro do Claude Code, `/mcp` mostra o servidor conectado e as ferramentas `cerebro_*`.

### OpêÂ§êÂ£o B ê¢â¬â `.mcp.json` na raiz de um projeto (escopo do projeto, versionêÂ¡vel)

Crie `/caminho/do/projeto/.mcp.json`:

```json
{
  "mcpServers": {
    "cerebro": {
      "command": "node",
      "args": ["/home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs"],
      "env": { "CEREBRO_DIR": "/home/voce/meu-cerebro" }
    }
  }
}
```

Na primeira vez, o Claude Code pede para aprovar o servidor do projeto.

### OpêÂ§êÂ£o C ê¢â¬â dentro do prêÂ³prio cêÂ©rebro

Se vocêÂª abre o Claude Code **na pasta do cêÂ©rebro**, nêÂ£o precisa nem de `CEREBRO_DIR`: o servidor detecta `AGENTS.md`/`CLAUDE.md` na pasta atual.

```json
{
  "mcpServers": {
    "cerebro": {
      "command": "node",
      "args": ["/home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs"]
    }
  }
}
```

---

## Codex (OpenAI)

Edite `~/.codex/config.toml` e acrescente:

```toml
[mcp_servers.cerebro]
command = "node"
args = ["/home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs"]

[mcp_servers.cerebro.env]
CEREBRO_DIR = "/home/voce/meu-cerebro"
```

Com escrita, adicione `"--escrita"` em `args`:

```toml
args = ["/home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs", "--escrita"]
```

Reinicie o Codex. As ferramentas aparecem como `cerebro_contexto`, `cerebro_buscar` etc.

---

## Claude Desktop

Abra o arquivo de configuraêÂ§êÂ£o:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

Acrescente (ou mescle com o que jêÂ¡ existe):

```json
{
  "mcpServers": {
    "cerebro": {
      "command": "node",
      "args": ["/home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs"],
      "env": { "CEREBRO_DIR": "/home/voce/meu-cerebro" }
    }
  }
}
```

Reinicie o Claude Desktop. O êÂ­cone de ferramentas mostra o servidor `cerebro`.

> Se o `node` nêÂ£o estiver no PATH do app (comum no macOS), use o caminho completo, por exemplo `/usr/local/bin/node` ou o caminho que `which node` devolve no terminal.

---

## Via `npx` ou clone (qualquer cliente)

O pacote nêÂ£o estêÂ¡ no registro do npm; o `npx` roda direto do GitHub (na primeira vez ele baixa e instala as dependêÂªncias, ~20 s):

```bash
npx -y github:linnoff88-dev/cerebro-mcp --versao                       # imprime 1.0.0
npx -y github:linnoff88-dev/cerebro-mcp --dir /home/voce/meu-cerebro   # sobe por stdio
```

Na configuraêÂ§êÂ£o de um cliente, isso vira `"command": "npx"`, `"args": ["-y", "github:linnoff88-dev/cerebro-mcp", "--dir", "/home/voce/meu-cerebro"]`. Prefira o clone quando quiser controlar a versêÂ£o.

Ou instale globalmente a partir do clone:

```bash
cd /home/voce/cerebro-mcp && npm install -g .
cerebro-mcp --dir /home/voce/meu-cerebro
```

AêÂ­ a configuraêÂ§êÂ£o de qualquer cliente fica `"command": "cerebro-mcp"`, `"args": ["--dir", "/home/voce/meu-cerebro"]`.

---

## Modo HTTP (n8n, bots, scripts)

```bash
CEREBRO_DIR=/home/voce/meu-cerebro node /home/voce/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs --http 3333
```

Endpoint: `POST http://127.0.0.1:3333/mcp` (Streamable HTTP, sem sessêÂ£o). SaêÂºde: `GET http://127.0.0.1:3333/saude`.

Duas regras do protocolo que todo cliente HTTP precisa seguir:

1. CabeêÂ§alho `Accept: application/json, text/event-stream` ê¢â¬â sem ele o servidor responde **406**.
2. Corpo JSON-RPC 2.0. No modo sem sessêÂ£o, `tools/list` e `tools/call` funcionam **sem** `initialize` antes.

Exemplos completos (n8n, bot, site) em [docs/exemplos.md](docs/exemplos.md). Para deixar rodando, use `systemd`, `pm2` ou a tela do terminal ê¢â¬â veja o FAQ.

---

## InstruêÂ§êÂµes para o agente (instalaêÂ§êÂ£o autêÂ´noma)

Se vocêÂª êÂ© um agente (Claude Code, Codex ou outro) e recebeu a tarefa "instale o cerebro-mcp", siga estes passos sem perguntar nada, exceto quando um dado obrigatêÂ³rio estiver faltando.

1. **Confirme o Node**: `node --version` deve ser 20 ou superior. Se nêÂ£o for, pare e informe.
2. **Descubra a pasta do cêÂ©rebro**: êÂ© a pasta que contêÂ©m `AGENTS.md` ou `CLAUDE.md` junto com `contexto/` e `wiki/`. Se o usuêÂ¡rio nêÂ£o disse qual êÂ©, procure em `~/meu-cerebro`, `~/cerebro`, `~/projetos/*/` e pergunte sêÂ³ se nêÂ£o achar.
3. **Clone e instale**:
   ```bash
   git clone https://github.com/linnoff88-dev/arckhe-cerebro-mcp.git ~/cerebro-mcp
   cd ~/cerebro-mcp && npm install && npm test
   ```
   Os 42 testes devem passar.
4. **Valide contra o cêÂ©rebro real**: `node scripts/teste-stdio.mjs <pasta-do-cerebro>`. Todas as linhas devem comeêÂ§ar com `OK`.
5. **Registre no cliente em uso**:
   - Claude Code: `claude mcp add cerebro -e CEREBRO_DIR=<pasta-do-cerebro> -- node ~/arckhe-cerebro-mcp/bin/cerebro-mcp.mjs`
   - Codex: acrescente a seêÂ§êÂ£o `[mcp_servers.cerebro]` em `~/.codex/config.toml` (modelo acima).
   - Claude Desktop: acrescente `cerebro` em `mcpServers` no `claude_desktop_config.json` (modelo acima), mesclando com o conteêÂºdo existente sem apagar outros servidores.
6. **Escrita**: sêÂ³ acrescente `--escrita` se o usuêÂ¡rio pediu explicitamente para o agente poder registrar decisêÂµes, fontes ou execuêÂ§êÂµes.
7. **Confirme**: liste as ferramentas (`claude mcp get cerebro`, ou uma chamada a `cerebro_rotas`) e mostre ao usuêÂ¡rio o caminho do cêÂ©rebro e se a escrita estêÂ¡ ligada.
8. **Nunca** copie o conteêÂºdo do cêÂ©rebro para outro lugar, nem exponha o modo HTTP fora de `127.0.0.1` sem o usuêÂ¡rio pedir.
