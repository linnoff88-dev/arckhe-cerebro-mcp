ï»¿# Como usar o seu segundo cêÂ©rebro

Guia rêÂ¡pido. O README completo do kit estêÂ¡ em https://github.com/linnoff88-dev/astra-2cerebro.

## Os 4 pilares

| Pilar | Pergunta | Onde vive |
|---|---|---|
| Contexto | O agente sabe quem eu sou e o que importa agora? | `contexto/`, `referencias/`, `wiki/` |
| ConexêÂµes | O agente alcanêÂ§a meus dados vivos? | `conexoes.md`, MCPs, `scripts/` |
| Capacidades | Uma frase dispara um fluxo que entrega algo? | `.claude/skills/`, `.agents/skills/` |
| CadêÂªncia | Coisas acontecem sem eu pedir, com registro? | `rotinas/` |

Ordem: Contexto ê¢â â ConexêÂµes ê¢â â Capacidades ê¢â â CadêÂªncia. NêÂ£o automatize o que ainda nêÂ£o funciona manualmente.

## O ciclo

```
/iniciar ê¢â â usar uma semana ê¢â â /auditar ê¢â â /evoluir ê¢â â construir ê¢â â /auditar ê¢â â ...
```

## Comandos

No Claude Code use `/comando`. No Codex use `$comando`.

| Comando | Para quêÂª |
|---|---|
| `/iniciar` | Dia 1. Sete perguntas. Cria o contexto inicial |
| `/entrevista <tema>` | Tirar algo da cabeêÂ§a e salvar em `entrevistas/` |
| `/wiki` | Transformar `fontes/` em pêÂ¡ginas interligadas em `wiki/` |
| `/vincular <alvo> "<quando usar>"` | Tornar algo achêÂ¡vel pelo manual |
| `/auditar` | Nota dos 4 pilares com evidêÂªncias. RelatêÂ³rio em `auditorias/` |
| `/evoluir` | Fechar uma lacuna da auditoria |
| `/rotina` | Criar uma rotina recorrente com registro |
| `/cerebro-3d` | Ver o conhecimento como um globo 3D |

## Primeiros 14 dias

1. **Dia 1:** `/iniciar`. Depois pergunte "quem sou eu e no que devo focar esta semana?".
2. **Dia 2:** escolha uma ferramenta de `conexoes.md` e peêÂ§a ao agente para conectêÂ¡-la.
3. **Dias 3 a 6:** use de verdade. Traga perguntas e decisêÂµes reais. PeêÂ§a para registrar decisêÂµes.
4. **Dia 7:** `/auditar`. Leia o relatêÂ³rio. Escolha uma lacuna.
5. **Dia 8:** `/evoluir`. Construa a melhoria.
6. **Dia 14:** `/auditar` de novo. Compare com `auditorias/historico.md`.

## Alimentando o cêÂ©rebro

- FaêÂ§a `/entrevista` sobre prioridades, equipe, clientes, produtos, processos, metas do ano. Vinte minutos por sessêÂ£o.
- Jogue transcriêÂ§êÂµes, exportaêÂ§êÂµes e documentos em `fontes/` e rode `/wiki`.
- PeêÂ§a "registre essa decisêÂ£o" sempre que decidir algo.

## Regras de ouro

- Contexto estêÂ¡vel em `contexto/` e `wiki/`. Dado que muda todo dia vem das conexêÂµes, nêÂ£o de arquivo copiado.
- Nunca apague: mova para `arquivo/`.
- Este cêÂ©rebro contêÂ©m dados pessoais. RepositêÂ³rio privado, sempre.
