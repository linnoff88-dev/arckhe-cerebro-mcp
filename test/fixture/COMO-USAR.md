# Como usar o seu segundo cÃ©rebro

Guia rÃ¡pido. O README completo do kit estÃ¡ em https://github.com/linnoff88-dev/astra-2cerebro.

## Os 4 pilares

| Pilar | Pergunta | Onde vive |
|---|---|---|
| Contexto | O agente sabe quem eu sou e o que importa agora? | `contexto/`, `referencias/`, `wiki/` |
| ConexÃµes | O agente alcanÃ§a meus dados vivos? | `conexoes.md`, MCPs, `scripts/` |
| Capacidades | Uma frase dispara um fluxo que entrega algo? | `.claude/skills/`, `.agents/skills/` |
| CadÃªncia | Coisas acontecem sem eu pedir, com registro? | `rotinas/` |

Ordem: Contexto â†’ ConexÃµes â†’ Capacidades â†’ CadÃªncia. NÃ£o automatize o que ainda nÃ£o funciona manualmente.

## O ciclo

```
/iniciar â†’ usar uma semana â†’ /auditar â†’ /evoluir â†’ construir â†’ /auditar â†’ ...
```

## Comandos

No Claude Code use `/comando`. No Codex use `$comando`.

| Comando | Para quÃª |
|---|---|
| `/iniciar` | Dia 1. Sete perguntas. Cria o contexto inicial |
| `/entrevista <tema>` | Tirar algo da cabeÃ§a e salvar em `entrevistas/` |
| `/wiki` | Transformar `fontes/` em pÃ¡ginas interligadas em `wiki/` |
| `/vincular <alvo> "<quando usar>"` | Tornar algo achÃ¡vel pelo manual |
| `/auditar` | Nota dos 4 pilares com evidÃªncias. RelatÃ³rio em `auditorias/` |
| `/evoluir` | Fechar uma lacuna da auditoria |
| `/rotina` | Criar uma rotina recorrente com registro |
| `/cerebro-3d` | Ver o conhecimento como um globo 3D |

## Primeiros 14 dias

1. **Dia 1:** `/iniciar`. Depois pergunte "quem sou eu e no que devo focar esta semana?".
2. **Dia 2:** escolha uma ferramenta de `conexoes.md` e peÃ§a ao agente para conectÃ¡-la.
3. **Dias 3 a 6:** use de verdade. Traga perguntas e decisÃµes reais. PeÃ§a para registrar decisÃµes.
4. **Dia 7:** `/auditar`. Leia o relatÃ³rio. Escolha uma lacuna.
5. **Dia 8:** `/evoluir`. Construa a melhoria.
6. **Dia 14:** `/auditar` de novo. Compare com `auditorias/historico.md`.

## Alimentando o cÃ©rebro

- FaÃ§a `/entrevista` sobre prioridades, equipe, clientes, produtos, processos, metas do ano. Vinte minutos por sessÃ£o.
- Jogue transcriÃ§Ãµes, exportaÃ§Ãµes e documentos em `fontes/` e rode `/wiki`.
- PeÃ§a "registre essa decisÃ£o" sempre que decidir algo.

## Regras de ouro

- Contexto estÃ¡vel em `contexto/` e `wiki/`. Dado que muda todo dia vem das conexÃµes, nÃ£o de arquivo copiado.
- Nunca apague: mova para `arquivo/`.
- Este cÃ©rebro contÃ©m dados pessoais. RepositÃ³rio privado, sempre.
