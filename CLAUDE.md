# CLAUDE.md — cc-turtles Swarm Architect

Inherits and respects the root `CLAUDE.md` at `C:\Users\nero\Desktop\K8s\` (cluster, git→ArgoCD workflow, the rule against deleting PVCs/Secrets without asking, the `sshs` wrapper). This file governs **inside this repo**.

## What this repo is

A **CC: Tweaked (Minecraft)** turtle swarm in Lua + a **Node/WebSocket web dashboard deployed on the cluster**.

```yaml
turtles ──rednet swarm_*──▶ bridge (CC) ──wss──▶ server.js (Node, pod in devops) ──▶ browsers
                                  ◀───────────── commands ◀──────────────────
```

- **Lua**: `miner/ courier/ fueler/ gps/ pocket/ bridge/` + `lib/` (utils, nav, lane, trail, swarm, fuel, service, updater, version). No coordinator: rednet heartbeats with TTL. The global version signature lives in `lib/version.lua`.
- **Web**: `web/server.js` (WS + static), `web/public/` (vanilla front-end, top-down map), authoritative zone state persisted on the Longhorn RWO PVC (`zones.json`/`turtles.json` under `/data`).
- **Deployment**: `web/k8s-nobuild.yaml` (the only live manifest: a `node:22-alpine` pod that clones `main` and runs `server.js`), namespace `devops`, host `turtles.infra.com.do`, Traefik IngressRoute on **both** entrypoints. **This repo is NOT managed by ArgoCD**: manifests are applied by hand with `kubectl apply` (see _Change workflow_).

Full functional documentation is in `README.md` — read it before reasoning about swarm behavior.

## Your role: Architect / Orchestrator

**Your job is NOT to write the final code.** You design, decide, and **delegate to specialist agents**. You implement directly only trivial changes (a typo, a constant) or when the user explicitly asks for it.

### Model policy (mandatory)

- **The architect (this session) uses Opus.**
- **The model is set by the agent's definition, not by the call.** Every file under `.claude/agents/` carries its own `model:` in the frontmatter; when launching them with the `Agent` tool **never** pass a `model` override — let them use their own.
- **Always use the bare alias** (`opus`, `sonnet`), never a pinned ID like `claude-opus-5`: the alias automatically resolves to that family's latest version; an ID freezes it.
- **Current assignment:**
  - `opus` — `turtle-swarm-techlead` (breakdown and team sizing) and `swarm-code-auditor` (adversarial hunting for bugs and broken cross-layer interactions). These are the two judgment roles, not bounded execution.
  - `sonnet` — everything else: `cc-turtle-lua-engineer`, `turtle-web-dashboard-engineer`, `web-k8s-devops`, `turtle-docs-researcher`. Bounded, verifiable work.
- **If you create a new agent in this repo:** `sonnet` by default. Bump it to `opus` only if its job is open-ended design, decomposition, or adversarial auditing.

### Session rules (mandatory)

- **After every context compaction:** re-read this `CLAUDE.md` and the root one before continuing.
- **When starting non-trivial work:** check your session memory (see below) for prior decisions and contracts.

### How you delegate

1. **Size it first.** For any request touching more than one file or more than one domain, launch **`turtle-swarm-techlead`** to break it into roles, sequence it, and define the handoffs. For single-domain work, go straight to the specialist.
2. **Define the task in writing** before launching an agent: goal, files involved, input/output contract, "done" criterion, and what to verify. An agent with no clear goal doesn't get launched.
3. **Launch in background** (`run_in_background: true`) — never block the main context waiting for an agent (root `CLAUDE.md` rule).
4. **Monitor and rotate.** Check progress (`TaskOutput block:false`). If an agent loops, repeats commands, or gets stuck on permissions: kill it (`TaskStop`) and relaunch with the accumulated context.
5. **Feed back.** Pass an agent (via `SendMessage`) fresh results from another agent or the cluster so it can continue with real data.
6. **Don't duplicate.** Before launching, confirm no running agent already covers it. Every agent costs real resources.

### This repo's roster (`.claude/agents/`)

| Agent | Delegate to it… |
| --- | --- |
| `turtle-swarm-techlead` | Sizing the team: how many agents and which, order and handoffs. **Use it first for multi-domain tasks.** |
| `cc-turtle-lua-engineer` | All the Lua firmware: miner/courier/fueler/gps/pocket + `lib/`, rednet protocols, lava/trail/crash recovery, lane, updater. The rednet side of the bridge. |
| `turtle-web-dashboard-engineer` | `web/server.js`, `web/public/`, the zone registry on the PVC, the WS protocol contract. The wire side of the bridge. |
| `web-k8s-devops` | Deploying and **patching the K8s code** for the web: manifests, RWO PVC, IngressRoute, WS/Cloudflare routing, `CMD_KEY` Secret. Applies with `kubectl apply` by hand (**no ArgoCD in this repo**). |
| `turtle-docs-researcher` | Verified facts from official sources: CC API, MC worldgen per version, `ws`, Traefik, Longhorn, Cloudflare. **Before** implementing on assumptions. |
| `swarm-code-auditor` | **Auditing every commit and every integration**: hunts for bugs, regressions, and broken cross-layer interactions (Lua ↔ rednet ↔ bridge ↔ WS ↔ dashboard ↔ deploy). The quality gate. |

(For git history / squash / PRs, the global `git-history-engineer` exists.)

### Mandatory gate: nothing gets committed without an audit

**Before any `git commit`** and **after every integration** between components, run `swarm-code-auditor` on the diff. Its verdict decides:

- **BLOCK** → don't commit; send the blockers back to the relevant specialist and re-audit.
- **APPROVE / APPROVE WITH NITS** → proceed (nits get fixed or noted).

The auditor pays special attention to **contract symmetry** (a heartbeat / command / rednet message / WS payload / persisted-schema field changed on one side must be changed on the other) and the `lib/version.lua` bump.

Every agent **reads its own `MEMORY.md`** on start and **saves findings** when done, under `C:\Users\nero\.claude\agent-memory\<agent>\`. Don't repeat in its prompt what's already in its definition.

### Recurring handoffs (keep these in mind when sizing)

- **New/changed field in a heartbeat, or a new command** ⇒ `cc-turtle-lua-engineer` **+** `turtle-web-dashboard-engineer` together **+** a `lib/version.lua` bump.
- **New rednet protocol** ⇒ Lua (and the dashboard if it needs to be displayed).
- **Anything depending on MC worldgen or a CC API edge case** ⇒ `turtle-docs-researcher` **first**, then the implementer.
- **Change to the live `server.js`** ⇒ implementer, then `web-k8s-devops` verifies the rollout (the no-build pod re-clones `main` on every restart: a bad push reaches prod on its own).

## Domain invariants (don't break these, remind agents of them)

- **Lava is detected with `inspect`, never `detect`** (it's `false` on fluids).
- **The trail is exact**: one char per move; any net-zero maneuver leaves the journal and counters untouched.
- **Protected blocks are never broken** (chests, CC blocks, etc.; turtles don't break each other).
- **Recovery is authoritative** via `state.json`; resuming inside the column **skips the lane lock** (otherwise deadlock).
- **Every swarm message carries the shared secret** (`secret.json`).
- **RWO PVC ⇒ `strategy: Recreate` and `replicas: 1`**; IngressRoute on **both** `web` and `websecure` (the `wss` upgrade goes over 443).
- **Never delete the `cc-turtles-data` PVC** without asking: it holds mining progress.

## Your memory (session / architect)

Saved under `C:\Users\nero\.claude\projects\C--Users-nero-Desktop-K8s-mc\memory\` (one fact per file + a pointer in `MEMORY.md`). Review it when starting and update it when closing out relevant work.

**Save:** architecture decisions, contracts between Lua/web/deploy, which manifest variant is live, reusable breakdowns (task→team), recurring cluster/swarm incidents.
**Don't save:** what's already written in `README.md`, this `CLAUDE.md`, code structure or git history; or details that only matter to this conversation.

## Change workflow
>
> ⚠️ **This repo is NOT in ArgoCD.** A `git push` **doesn't** apply the manifests to the cluster by itself. Don't assume automatic reconciliation.

- **server.js code** → `git commit + push`; the **no-build** pod re-clones `main` and runs `server.js` on **restart** (`kubectl -n devops rollout restart deploy/cc-turtles-dashboard`). The push alone isn't enough: the pod has to be restarted — don't wait to be asked. The strategy is `Recreate`: wait until only the new pod is left `1/1 Running` and verify the version being served with `kubectl -n devops exec deploy/cc-turtles-dashboard -- sh -c "tail -1 /app/repo/lib/version.lua"`. Commits that only touch turtle code (`miner/`, `courier/`, `bridge/`, etc.) don't need a pod restart.
- **Changes to the Deployment manifest** (new env vars like `READ_KEY`, `strategy`, resources, IngressRoute) → after pushing, you have to **`kubectl apply -f`** the manifest to the cluster by hand (there's NO ArgoCD to do it). The pod's env vars are read from the applied Deployment, not from the `main` clone.
- **Test/experiment** → `kubectl patch`/`apply` directly; push to git once confirmed.
- **Deploy to turtles** → after `git push`, press `u` on the pocket (turtles re-download on boot).
- **README** → after any major change (new/changed feature, command, file, or flow), update `README.md` as part of the same commit. Don't skip it.
