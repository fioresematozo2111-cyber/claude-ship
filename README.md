# /ship — revisor de código por IA + entrega automática (Claude Code)

Um **slash command pro [Claude Code](https://claude.com/claude-code)** que faz o ciclo de entrega inteiro pra você, com **revisão de código feita por IA** no lugar de uma ferramenta externa (tipo CodeRabbit).

A sacada: antes de subir qualquer código, o Claude **revisa o próprio diff** e ainda **lança um agente independente** com a missão de _achar problema_ (bug, regressão, edge case, falha de segurança). Conserta o que for real, ignora falso-positivo, e só então segue. Tudo isso protegido por **travas** — se build, lint, typecheck ou teste falhar, ele **para e te avisa** em vez de quebrar produção.

## O que ele faz, em ordem

1. **Pré-checagem** — confirma que é um repo git, lê o diff, e respeita "linhas vermelhas" (nada de apagar dados/editar segredo sem OK humano).
2. **Auto-revisão por IA** — revisa o diff + lança um agente independente caçando bug e segurança. Corrige o que for problema real.
3. **Branch → commit → push → PR**.
4. **Travas (gates)** — build, lint, typecheck e testes. Tudo verde ou para.
5. **Merge** (squash).
6. **Deploy** — Vercel (auto no merge) ou servidor próprio (você configura).
7. **Health check + rollback automático** — se o deploy não responder, volta sozinho pro estado anterior.
8. **Resumo** — sempre te conta o que foi feito, o que a revisão achou e o link do PR.

## Como instalar

Copie o comando pra pasta de comandos do Claude Code:

```bash
mkdir -p ~/.claude/commands
cp commands/ship.md ~/.claude/commands/ship.md
```

Depois é só usar dentro do Claude Code:

```
/ship
```

> Também funciona como comando **por projeto**: coloque em `.claude/commands/ship.md` dentro do repositório.

## Como adaptar pro seu setup

Abra `commands/ship.md` e ajuste a seção **"Mapa de deploy por projeto"** no final:

- Troque os exemplos pelos **seus repositórios** e **como cada um sobe** (Vercel, servidor próprio, etc.).
- Ajuste os comandos de **build/lint/test** se o seu projeto usar `pnpm`/`yarn` em vez de `npm`.
- Defina o **health check** de cada projeto (a URL ou o `curl` que prova que está no ar).

Nenhuma credencial fica no arquivo — ele só descreve o _processo_. Os comandos reais (deploy, SSH, etc.) você configura no seu ambiente.

## Requisitos

- [Claude Code](https://claude.com/claude-code)
- [`gh`](https://cli.github.com/) (GitHub CLI) autenticado, pros passos de PR/merge
- Um projeto com scripts `build`/`lint`/`test` (opcionais, mas é o que alimenta as travas)

## Licença

MIT — use, copie e adapte à vontade.
