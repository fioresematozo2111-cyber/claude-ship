---
description: Ciclo de entrega automática com auto-revisão por IA — revisa o diff (+ agente independente), roda as travas, faz deploy, health check e rollback
---

# /ship — Ciclo de entrega automática (revisão por IA, sem ferramenta externa)

Você vai levar a mudança atual do código até produção, do começo ao fim, SEM pedir OK — **mas só enquanto todas as travas estiverem verdes.** Se qualquer trava ficar vermelha, PARE, não deploye, e avise o usuário em linguagem simples com o que travou.

A ideia: substituir um revisor externo (tipo CodeRabbit) pelo próprio modelo + um agente independente que caça problema. Você revisa, conserta o que for real, e só então sobe.

---

## Passo 0 — Pré-checagem (nunca pular)

1. Confirme que está num repositório git (`git rev-parse --is-inside-work-tree`). Se não, pare e avise.
2. Identifique o projeto pelo remote (`git remote -v`) e o destino de deploy (ver "Mapa de deploy" no fim — você customiza isso).
3. Rode `git status` + `git diff`. **Nunca** `git add -A` no escuro — adicione **arquivos específicos**.
4. **LINHA VERMELHA — exige OK humano (não automatize):** apagar/dropar dados, `DELETE`/`UPDATE` em massa, derrubar volume de banco, editar `.env`/`nginx.conf`/`sshd_config`/credenciais, mudar DNS/billing. Se a tarefa envolve isso, pare e pergunte.

## Passo 1 — AUTO-REVISÃO do diff (substitui o revisor externo)

Antes de subir, **revise o diff a fundo você mesmo.** Para não ter o ponto cego de quem escreveu o código:

1. **Lance um agente independente** passando o diff e os arquivos tocados, com a missão de **ACHAR problema**: bugs, regressões, edge cases, e segurança (SQL injection, XSS, command injection, endpoint sem auth, credencial hardcoded, input sem validação, dado sensível em log). Peça veredito + localização + severidade.
2. **Triagem:** corrija tudo que for problema real. Falso-positivo/irrelevante → ignore e registre o porquê pro aviso final.
3. Para mudanças maiores, lance 2-3 agentes com lentes diferentes (correção / segurança / simplificação) e cruze os achados.
4. Itere até o diff ficar limpo.

## Passo 2 — Branch + commit + push + PR

1. Se estiver na branch principal, crie branch: `git checkout -b <descrição-curta>`.
2. `git add` dos arquivos específicos e commit com mensagem clara.
3. `git push -u origin <branch>`.
4. `gh pr create --fill` (corpo explicando o que muda na prática). O PR serve pro build de preview (ex.: Vercel) e pro histórico.

## Passo 3 — TRAVAS (gates). Tudo verde ou para.

Use o gerenciador do projeto (npm/pnpm/yarn conforme o lockfile):

1. **Build:** `npm run build` (local) e/ou build de preview = sucesso.
2. **Lint:** `npm run lint` — a trava é **não introduzir erro NOVO nos arquivos que o PR mexeu** (erro pré-existente em arquivo não tocado não bloqueia, mas avise).
3. **Typecheck:** `npx tsc --noEmit` se houver `tsconfig.json`.
4. **Testes:** `npm test` se existir script. Se não houver, registre "sem testes" no aviso (não invente).

**Qualquer trava vermelha → PARE. Não faça merge, não deploye. Avise com o erro exato.**

## Passo 4 — Merge

`gh pr merge <n> --squash --delete-branch`.

## Passo 5 — Deploy (conforme o destino do projeto)

Ajuste para o seu caso no "Mapa de deploy" abaixo. Dois padrões comuns:

**Projetos Vercel** (tem `.vercel`/`vercel.json`):
- O merge na branch principal dispara deploy automático. Acompanhe até `success`/`Ready`.
- (Alternativa: `vercel --prod` se o CLI estiver instalado.)

**Projetos em servidor próprio (VPS)** — exemplo de procedimento (troque pelos seus comandos):
- `ssh <seu-servidor>` → `cd <diretório-do-app>` → `git pull` → `npm ci` → `npm run build` → reiniciar o serviço.

**Destino desconhecido?** Não chute. PARE e pergunte como aquele projeto sobe.

## Passo 6 — Health check + rollback automático

- **Vercel:** deployment `success`/`Ready` **e** a URL responde — 2xx/3xx é saudável (302 pro login é normal em app com auth).
- **Servidor próprio:** um `curl` simples no endpoint de saúde, ex.: `curl -fsS http://127.0.0.1:<porta> >/dev/null && echo OK`.

**Se falhar → ROLLBACK automático:**
- **Vercel:** `vercel rollback` ou promover o deployment anterior que estava `Ready`.
- **Servidor próprio:** voltar pro commit anterior (`git reset --hard <commit_anterior>`), rebuildar, reiniciar o serviço, re-checar o health check.
- Depois do rollback, **avise** o que foi revertido e qual o erro.

## Passo 7 — Avisar (sempre)

Resumo curto: **o que foi entregue, o que a auto-revisão achou e corrigiu (e o que foi ignorado e por quê), e o link do PR.** Automático nunca é silencioso.

---

## Mapa de deploy por projeto (customize)

Substitua pelos seus projetos. Exemplo:

| Remote (repo) | Destino | Deploy | Health check |
|---|---|---|---|
| `<seu-repo-vercel>` | Vercel | auto no merge / `vercel --prod` | deployment `success` + URL 2xx/3xx |
| `<seu-repo-vps>` | Servidor próprio | `ssh` + git pull + npm ci + build + restart do serviço | `curl http://127.0.0.1:<porta>` |

> Repos com sócio/equipe: sempre via PR (pro time ver o histórico), nunca `force-push` em branch compartilhada.
