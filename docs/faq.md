# Perguntas frequentes

**O que Ã© MCP?**
Model Context Protocol: um padrÃ£o aberto para um modelo de IA chamar ferramentas e ler recursos de um programa externo. Claude Code, Codex, Claude Desktop e vÃ¡rios outros clientes falam MCP. O `cerebro-mcp` Ã© um "servidor" desse protocolo: o cliente sobe o processo, pergunta quais ferramentas existem e as chama quando precisa.

**Preciso do kit astra-2cerebro?**
O servidor lÃª a estrutura que o kit cria (`contexto/`, `wiki/`, `decisoes/registro.md`, `rotinas/registro.md`, `conexoes.md`...). Qualquer pasta com `AGENTS.md` ou `CLAUDE.md` sobe, e `cerebro_buscar`/`cerebro_ler` funcionam em qualquer Markdown, mas as ferramentas especÃ­ficas devolvem "(ausente)" para arquivos que nÃ£o existirem.

**O cÃ©rebro precisa estar na mesma mÃ¡quina?**
Sim. O servidor lÃª o disco local. Se o cÃ©rebro vive num repositÃ³rio git, clone-o na mÃ¡quina onde o cliente roda.

**Posso usar dois clientes ao mesmo tempo?**
Sim. Cada cliente sobe o prÃ³prio processo do servidor e todos leem a mesma pasta. NÃ£o hÃ¡ cache: uma nota alterada por um cliente aparece para o outro na chamada seguinte. Escritas simultÃ¢neas no mesmo arquivo sÃ£o improvÃ¡veis (cada operaÃ§Ã£o Ã© um acrÃ©scimo rÃ¡pido), mas se vocÃª tiver muitos agentes escrevendo, ligue `--escrita` em um sÃ³.

**Como sei se a escrita estÃ¡ ligada?**
No `tools/list`: com escrita sÃ£o 13 ferramentas, sem escrita 10. O servidor tambÃ©m escreve `(escrita ligada)` ou `(escrita desligada)` no stderr ao subir, e as instruÃ§Ãµes que ele envia ao cliente dizem o modo.

**A escrita pode apagar algo?**
NÃ£o. As trÃªs operaÃ§Ãµes sÃ³ acrescentam: uma entrada ao fim de `decisoes/registro.md`, um arquivo novo em `fontes/` (com sufixo se o nome jÃ¡ existir), uma linha nova numa tabela.

**Por que a busca nÃ£o achou uma skill em `.claude/skills`?**
Porque `.claude`, `.agents`, `.codex`, `apps`, `.git` e `node_modules` ficam fora da busca de propÃ³sito â€” sÃ£o cÃ³digo e ferramentas, nÃ£o conhecimento. `cerebro_ler(".claude/skills/x/SKILL.md")` continua funcionando se vocÃª pedir o caminho.

**A busca Ã© semÃ¢ntica?**
NÃ£o. Ã‰ busca por termos, sem acento e sem caixa, com pesos por onde o termo aparece (tÃ­tulo, caminho, wikilinks, frontmatter, corpo). Ã‰ rÃ¡pida, previsÃ­vel e nÃ£o precisa de Ã­ndice nem de modelo. Para "perguntas abertas", o padrÃ£o que funciona Ã©: o agente chama `cerebro_buscar` com 2 ou 3 termos, lÃª os melhores com `cerebro_ler` e responde.

**Quantas notas aguenta?**
Cada busca lÃª todos os `.md`. Com algumas centenas de notas Ã© instantÃ¢neo; com alguns milhares leva dezenas de milissegundos. Se um dia for gargalo, o lugar para um Ã­ndice Ã© `Cerebro.buscar` â€” o resto do servidor nÃ£o muda.

**Funciona no Windows?**
Sim, com Node 20+. Use caminhos do Windows nas configuraÃ§Ãµes (`C:\\Users\\voce\\meu-cerebro`) e `node` no PATH. A verificaÃ§Ã£o de caminho usa `path.sep` da plataforma.

**O servidor sobe mas o cliente diz "sem ferramentas".**
Quase sempre Ã© a pasta: veja o stderr do cliente (no Claude Code, `claude mcp get cerebro` e os logs). Se aparecer `Nenhum cÃ©rebro encontrado` ou `nÃ£o parece um cÃ©rebro`, corrija `CEREBRO_DIR`/`--dir`.

**Por que o modo HTTP responde 406?**
Falta o cabeÃ§alho `Accept: application/json, text/event-stream`. O SDK exige os dois tipos. Veja [exemplos.md](exemplos.md).

**Posso expor o HTTP na rede?**
SÃ³ com um proxy autenticado na frente. O servidor nÃ£o tem autenticaÃ§Ã£o, e um cÃ©rebro tem dados pessoais. Ver [seguranca.md](seguranca.md).

**Como atualizo?**
`cd /caminho/cerebro-mcp && git pull && npm install && npm test`. Os clientes apontam para o mesmo `bin/cerebro-mcp.mjs`, entÃ£o nÃ£o precisa reconfigurar nada.

**Onde vejo o que mudou entre versÃµes?**
[CHANGELOG.md](../CHANGELOG.md). A versÃ£o que o servidor anuncia ao cliente vem do arquivo `VERSION`.

**Posso usar o nÃºcleo sem MCP?**
Sim: `import { Cerebro } from '/caminho/cerebro-mcp/src/cerebro.mjs'`, depois `new Cerebro('/caminho/do/cerebro').buscar('termo')`. Sem dependÃªncia externa.

**Como contribuo ou reporto um problema?**
Abra uma issue em https://github.com/linnoff88-dev/cerebro-mcp. Se for um caso de caminho que passou pela verificaÃ§Ã£o de seguranÃ§a, inclua o caminho e o sistema operacional.
