ï»¿# Perguntas frequentes

**O que êÂ© MCP?**
Model Context Protocol: um padrêÂ£o aberto para um modelo de IA chamar ferramentas e ler recursos de um programa externo. Claude Code, Codex, Claude Desktop e vêÂ¡rios outros clientes falam MCP. O `cerebro-mcp` êÂ© um "servidor" desse protocolo: o cliente sobe o processo, pergunta quais ferramentas existem e as chama quando precisa.

**Preciso do kit astra-2cerebro?**
O servidor lêÂª a estrutura que o kit cria (`contexto/`, `wiki/`, `decisoes/registro.md`, `rotinas/registro.md`, `conexoes.md`...). Qualquer pasta com `AGENTS.md` ou `CLAUDE.md` sobe, e `cerebro_buscar`/`cerebro_ler` funcionam em qualquer Markdown, mas as ferramentas especêÂ­ficas devolvem "(ausente)" para arquivos que nêÂ£o existirem.

**O cêÂ©rebro precisa estar na mesma mêÂ¡quina?**
Sim. O servidor lêÂª o disco local. Se o cêÂ©rebro vive num repositêÂ³rio git, clone-o na mêÂ¡quina onde o cliente roda.

**Posso usar dois clientes ao mesmo tempo?**
Sim. Cada cliente sobe o prêÂ³prio processo do servidor e todos leem a mesma pasta. NêÂ£o hêÂ¡ cache: uma nota alterada por um cliente aparece para o outro na chamada seguinte. Escritas simultêÂ¢neas no mesmo arquivo sêÂ£o improvêÂ¡veis (cada operaêÂ§êÂ£o êÂ© um acrêÂ©scimo rêÂ¡pido), mas se vocêÂª tiver muitos agentes escrevendo, ligue `--escrita` em um sêÂ³.

**Como sei se a escrita estêÂ¡ ligada?**
No `tools/list`: com escrita sêÂ£o 13 ferramentas, sem escrita 10. O servidor tambêÂ©m escreve `(escrita ligada)` ou `(escrita desligada)` no stderr ao subir, e as instruêÂ§êÂµes que ele envia ao cliente dizem o modo.

**A escrita pode apagar algo?**
NêÂ£o. As trêÂªs operaêÂ§êÂµes sêÂ³ acrescentam: uma entrada ao fim de `decisoes/registro.md`, um arquivo novo em `fontes/` (com sufixo se o nome jêÂ¡ existir), uma linha nova numa tabela.

**Por que a busca nêÂ£o achou uma skill em `.claude/skills`?**
Porque `.claude`, `.agents`, `.codex`, `apps`, `.git` e `node_modules` ficam fora da busca de propêÂ³sito ê¢â¬â sêÂ£o cêÂ³digo e ferramentas, nêÂ£o conhecimento. `cerebro_ler(".claude/skills/x/SKILL.md")` continua funcionando se vocêÂª pedir o caminho.

**A busca êÂ© semêÂ¢ntica?**
NêÂ£o. êâ° busca por termos, sem acento e sem caixa, com pesos por onde o termo aparece (têÂ­tulo, caminho, wikilinks, frontmatter, corpo). êâ° rêÂ¡pida, previsêÂ­vel e nêÂ£o precisa de êÂ­ndice nem de modelo. Para "perguntas abertas", o padrêÂ£o que funciona êÂ©: o agente chama `cerebro_buscar` com 2 ou 3 termos, lêÂª os melhores com `cerebro_ler` e responde.

**Quantas notas aguenta?**
Cada busca lêÂª todos os `.md`. Com algumas centenas de notas êÂ© instantêÂ¢neo; com alguns milhares leva dezenas de milissegundos. Se um dia for gargalo, o lugar para um êÂ­ndice êÂ© `Cerebro.buscar` ê¢â¬â o resto do servidor nêÂ£o muda.

**Funciona no Windows?**
Sim, com Node 20+. Use caminhos do Windows nas configuraêÂ§êÂµes (`C:\\Users\\voce\\meu-cerebro`) e `node` no PATH. A verificaêÂ§êÂ£o de caminho usa `path.sep` da plataforma.

**O servidor sobe mas o cliente diz "sem ferramentas".**
Quase sempre êÂ© a pasta: veja o stderr do cliente (no Claude Code, `claude mcp get cerebro` e os logs). Se aparecer `Nenhum cêÂ©rebro encontrado` ou `nêÂ£o parece um cêÂ©rebro`, corrija `CEREBRO_DIR`/`--dir`.

**Por que o modo HTTP responde 406?**
Falta o cabeêÂ§alho `Accept: application/json, text/event-stream`. O SDK exige os dois tipos. Veja [exemplos.md](exemplos.md).

**Posso expor o HTTP na rede?**
SêÂ³ com um proxy autenticado na frente. O servidor nêÂ£o tem autenticaêÂ§êÂ£o, e um cêÂ©rebro tem dados pessoais. Ver [seguranca.md](seguranca.md).

**Como atualizo?**
`cd /caminho/cerebro-mcp && git pull && npm install && npm test`. Os clientes apontam para o mesmo `bin/cerebro-mcp.mjs`, entêÂ£o nêÂ£o precisa reconfigurar nada.

**Onde vejo o que mudou entre versêÂµes?**
[CHANGELOG.md](../CHANGELOG.md). A versêÂ£o que o servidor anuncia ao cliente vem do arquivo `VERSION`.

**Posso usar o nêÂºcleo sem MCP?**
Sim: `import { Cerebro } from '/caminho/arckhe-cerebro-mcp/src/cerebro.mjs'`, depois `new Cerebro('/caminho/do/cerebro').buscar('termo')`. Sem dependêÂªncia externa.

**Como contribuo ou reporto um problema?**
Abra uma issue em https://github.com/linnoff88-dev/arckhe-cerebro-mcp. Se for um caso de caminho que passou pela verificaêÂ§êÂ£o de seguranêÂ§a, inclua o caminho e o sistema operacional.
