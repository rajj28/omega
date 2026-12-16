# OMEGA-NOTES

Research notes for a coding agent that will build an Omega agent team. Every claim cites a file.
"not found" means I searched and found nothing. I did not guess.

## Sources and how to read the citations

- Repo: `github.com/future-agi/omega`, branch `main`, commit `f8d3e2e1` ("fix(cli): recover TUI session on /login …", #325).
  `git ls-remote https://github.com/future-agi/omega main` returned the same SHA as this checkout.
- npm: `@future-agi/omega-core`, `-sdk`, `-memory`, `-code-worker-adapter`, all at `1.4.1`, fetched with
  `npm pack`. I read them only with grep and did not execute them. In this file, `npm:core/…` means a path inside
  the `@future-agi/omega-core@1.4.1` tarball (same for `npm:sdk/`, `npm:memory/`, `npm:cwa/`).
- Paths without a prefix are repo-relative. `a.ts:10-20` means lines 10 to 20.

### Package names: workspace vs npm

- In the repo, code imports `@omega/*` workspace names (`examples/cookbook/39-crash-safe-workflow/index.mjs:21-32`).
  On npm, those packages are published as `@future-agi/omega-<name>`. `@omega/*` on npm belongs to someone else
  (`release/distribution.json:5-8`, `release/distribution.json` key `thirdPartyHeld`).
- The mapping is in `release/npm-publish-receipts.json:20-21,35-36,50-51,140-141`:
  `@omega/memory`→`@future-agi/omega-memory`, `@omega/core`→`@future-agi/omega-core`,
  `@omega/sdk`→`@future-agi/omega-sdk`, `@omega/code-worker-adapter`→`@future-agi/omega-code-worker-adapter`.
- Recipes 41, 52 (part 2/3) and 53 run the built CLI, `packages/cli/dist/index.js`
  (`examples/cookbook/41-nightly-scheduled-agent/index.mjs:23`, `52-…/index.mjs:39`, `53-…/index.mjs:27`).
  The CLI ships as `@future-agi/omega`, a fifth package not in the list above (`release/npm-publish-receipts.json:5-6`).
- The symbols the recipes use are all present in npm core 1.4.1: `npm:core/dist/index.d.ts` re-exports
  `./workflow.js` (l.254), `./runtime.js` (l.371), `./subagents.js` (l.398) and `./framework.js` (l.405).
  `liveOrScripted` comes from `npm:core/dist/testing.d.ts:14`, the `./testing` subpath.
- `@future-agi/omega-sdk` does not re-export `defineTeam`, `defineWorkflow`, `AgentWorkflowRunner` or
  `CommandSubagentRunner`. Grep of `packages/sdk/src/index.ts` for them: not found. Its README says
  "Framework functions come from `@omega/core`" (`packages/sdk/README.md:3`).

## Cookbook 39: crash-safe workflow

Files: `examples/cookbook/39-crash-safe-workflow/{index.mjs,README.md,index.test.mjs}`.

**Imports** (`index.mjs:17-34`): Node `spawn`, `readFileSync`, `renameSync`, `writeFileSync`, `join`, `fileURLToPath`;
`@omega/core`: `AgentWorkflowRunner, OmegaRuntime, ProviderRegistry, ToolRegistry, agentStep, defineWorkflow,
inputStep, outputStep, tool, toolStep`; `@omega/core/testing`: `liveOrScripted`; repo helpers (not Omega)
`appendJsonLine, isMain, readJsonLines, tempDir` from `../_shared/fixtures.mjs` (`_shared/fixtures.mjs:2-8`).

**Functions and options:**
- `tool({ name, description, inputSchema, execute })` defines the tools (`index.mjs:46-76`).
- `defineWorkflow({ id, name, steps: [...] }).workflow` (`index.mjs:107-122`) with steps `inputStep()`,
  `toolStep(id, toolName, { arguments: {…"{{input.x}}"…}, retry: { maxAttempts: 3, backoffMs: 20 } })`,
  `agentStep(id, spec, { input: "…{{nodes.charge_card.content.amountUsd}}…" })` and
  `outputStep("final", { inputFrom: "nodes.confirm.content" })`. Steps run in order, one per superstep
  (`index.mjs:103-105`); without `edges` they are linked in order (`packages/core/src/framework.ts:3860-3862`).
- The agent spec is `{ id, name, instructions, model: model.id, tools: [] }` (`index.mjs:95-101`).
- `new OmegaRuntime({ tools, providers: new ProviderRegistry().register(model) })` (`index.mjs:141`).
- `new AgentWorkflowRunner({ runtime, agents: [spec], onEvent })` (`index.mjs:142`).
- Fresh run: `runner.run(workflow, { input: ORDER })` (`index.mjs:176`).
- Resume: `runner.resume(workflow, { input: checkpoint.state.input }, { checkpoint })` (`index.mjs:163`).
- `liveOrScripted({ scripted: { id, turns }, maxCalls: 1 })` (`index.mjs:92`). It uses a real model when
  `OMEGA_LIVE_MODEL=<vendor>:<model>` is set, else a scripted one (`index.mjs:12-13`).

**Where checkpoints go on disk.** Omega does not choose the location. The caller's `onEvent` handler does:
- On `event.kind === "workflow.checkpointed"`, the recipe writes `{ workflowRunId, checkpoint }` to
  `<dir>/checkpoint.json.tmp`, then renames it to `<dir>/checkpoint.json` (atomic replace). It also appends
  a line to `<dir>/checkpoints.jsonl` (`index.mjs:128-135`, path at `index.mjs:40`).
- `<dir>` is a temporary directory from `tempDir("omega-cookbook-39-")`, removed when the process exits
  (`index.mjs:166`, `README.md:48,71`).
- The runner awaits `onEvent`, so each checkpoint is on disk before the next superstep starts
  (`index.mjs:125-127`; `packages/core/src/workflow.ts:1938-1950` emits the event).
- README: "You own the storage. A checkpoint your saver skips is lost, and a saver that throws fails the run"
  (`README.md:288`).

**How a restarted process resumes without redoing work:**
- `resumeFromDisk` reads `checkpoint.json` and calls `runner.resume(...)` with the same workflow, tools and
  model (`index.mjs:158-164`). A checkpoint holds `phase`, `superstep`, `completedNodeIds`, `nextNodeIds` and `state.input` (`index.mjs:133,182`).
- `resume`: "Completed nodes are not re-run." From an `after_superstep` checkpoint, the run continues with
  `nextNodeIds`. From a `failed` checkpoint, the failed nodes run again (`packages/core/src/workflow.ts:997-1013`).
  The first nodes to run are chosen at `packages/core/src/workflow.ts:4507-4513`.
- The step that was running when the process died runs again, because checkpoints are taken only between
  supersteps. Give side-effecting calls an idempotency key (`README.md:286`; `index.mjs:71-72`).
- Without a durable tool journal, a warning is printed: `[OMEGA_WORKFLOW_TOOL_JOURNAL_ABSENT]`
  (`README.md:50-52`). A file journal is used when `OMEGA_TOOL_JOURNAL_DIR` is set
  (`packages/core/src/tool-journal-default.ts:35,96-103`).
- Resume needs the same step and edge ids, tools and models. "The checkpoint stores data, not code" (`README.md:289`).
- `omega workflow run` saves a run only when it returns, so a killed CLI run cannot be resumed (`README.md:290`).

## Cookbook 41: nightly scheduled agent

Files: `examples/cookbook/41-nightly-scheduled-agent/{index.mjs,nightly.schedule.json,omega.agent.json,README.md}`.

**Imports** (`index.mjs:16-20`): only Node's `spawnSync`, `fs` functions, `join`, `fileURLToPath`, and the
`isMain`/`tempDir` fixtures. There is no Omega library import. All work goes through the CLI
`packages/cli/dist/index.js` (`index.mjs:23`).

**Commands and flags:**
- Each CLI call runs with `cwd` set to the project directory, `HOME=<dir>/.home`, `OMEGA_NO_UPDATE_CHECK=1`,
  every `OMEGA_*`/`OTEL_*` variable removed, and `timeout: 60_000` (`index.mjs:29-44`).
- Queue a run: `omega durable-task due-run --spec omega.agent.json --schedule-file nightly.schedule.json
  --run-store .omega/runs.sqlite --input-template "Write the digest for {epochId}." [--now <iso>] --json`
  (`index.mjs:59-71`).
- Drain the queue: `omega worker --run-store .omega/runs.sqlite --max-runs 10 --json` (`index.mjs:76`).
- Exit codes: 0 when every run succeeded or nothing was queued; 1 when idle with `--fail-on-idle`; 2 when a run
  failed (`README.md:192`).
- Schedule file: `{ scheduleId, taskId, cadence: "daily", lastRunAt }` (`nightly.schedule.json:1-6`).
  Agent spec: `{ id, name, instructions, model: "echo" }` (`omega.agent.json`).
- Cron line: `*/15 * * * * cd /path/to/omega && node examples/cookbook/41-nightly-scheduled-agent/index.mjs tick "$HOME/digest" >> "$HOME/digest/tick.log" 2>&1`
  (`README.md:230`).

**Where state is stored on disk:**
- Runs are queued in SQLite at `<project>/.omega/runs.sqlite` (`index.mjs:25`; `README.md:6`).
- `lastRunAt` lives in `<project>/nightly.schedule.json`. The recipe advances it only after a successful run
  (`index.mjs:73-88`).

**How it avoids redoing work:**
- The epoch id is computed from the due time (`lastRunAt` + interval), not from the current time.
  Runs are keyed `scheduleId::taskId::epochId`, and `due-run` checks the store for that key before
  queueing, reporting `alreadyQueued=1` if it exists (`README.md:158-160`).
- A failed night leaves `lastRunAt` unchanged, so the same epoch is queued again, up to 3 runs.
  After that, only `--force` queues a new epoch (`README.md:243,252`).
- After downtime, each tick catches up one missed night, oldest first (`README.md:254`).
- The CLI worker serves only the echo, chat-completions or anthropic providers (`index.mjs:11-12`).
  Tools declared there are stubs; real tools need a `DurableRunWorker` in your own process (recipe 40)
  (`README.md:255`).

## Cookbook 46: `defineTeam` (planner → solver → verifier)

Files: `examples/cookbook/46-planner-solver-verifier-team/index.mjs`.

**Imports:** `{ agent, createOmega, defineTeam, tool }` from `@omega/core`, and `{ lastToolOutputs, scriptedModel }`
from `@omega/core/testing` (`index.mjs:14-16`).

**Usage:**
- `agent({ id, name, instructions, model: model.id, tools: [...] })` for each role (`index.mjs:77-83`).
- `defineTeam({ name, agents: [planner, solver, verifier], handoff: "previous" })` (`index.mjs:138`).
- `createOmega({ providers: [model], agents: [...] })`, then `app.runWorkflow(team, question)` (`index.mjs:139-140`).
- The result has `run.steps`, each with `kind`, `superstep` and `output.{agentId, content, toolResults}`, plus
  `run.status` and `run.output` (`index.mjs:146-151`).

**How roles hand off work:**
- `defineTeam` builds a linear workflow (nodes, edges and output): `input → agent_1_<id> → agent_2_<id> → … → final`. The output is the
  last agent's `.content` (`packages/core/src/framework.ts:3778-3833`).
- `handoff` modes (`framework.ts:1668-1686`, implemented at `:3841-3855`): `"input-and-previous"` (default:
  original request plus the previous answer), `"previous"` (only the previous answer, `inputFrom: nodes.<prev>.content`),
  `"transcript"` (input plus every earlier answer, each under `<agent name> answered:`).
- Each agent's tools travel beside the graph in a WeakMap. A copy of the team (spread or JSON) loses them
  (`framework.ts:3833-3838`).
- Separately, agents can hand off dynamically with `handoffs` / `handoffPolicies` and `maxHandoffs` in
  `app.run` (`framework.ts:389-397,668-676`).

## Cookbook 52: `CommandSubagentRunner` (external CLI as subagent)

Files: `examples/cookbook/52-supervise-cli-subagents/{index.mjs,reviewer-cli.mjs}`.

**Imports** (`index.mjs:25-34`): `CommandSubagentRunner, FileSubagentSessionStore, InMemoryTraceSink,
LocalSandbox, SubagentSupervisor, compareSubagentSessionReplays, createShellSubagentProfile,
createSubagentSessionReplay` from `@omega/core`.

**Arguments:**
- The profile: `createShellSubagentProfile({ id, name, command: process.execPath, args: [REVIEWER_CLI, ...flags],
  env: { REVIEW_STYLE: "terse" }, timeoutMs })` (`index.mjs:47-56`).
- Profile fields: `id, name, runtime, command, args, cwd, env, timeoutMs, allowedTools, memoryScope, …`
  (`packages/core/src/subagents.ts:44-56`).
- `runtime` is inferred from the command's basename: `code-agent`/`agent-cli` → `code-agent`, … , else
  `shell` (`subagents.ts:2462-2480`).
- Run call: `new CommandSubagentRunner().run({ task, profile, sandbox, trace, parent: { agentId: "lead" } })`
  (`index.mjs:64`).
- Run input fields: `task, profile, sandbox, trace, parent, stdin, timeoutMs, cwd, env, metadata, signal,
  previewChars, traceValueFree, onStdoutChunk, onStderrChunk` (`subagents.ts:69-93`).
- The task is written to the child's **stdin** (`stdin = input.stdin ?? input.task`, `subagents.ts:1034`).
  It is not passed as an argument. The stand-in CLI reads stdin until EOF (`reviewer-cli.mjs:18-23`).

**Working directory:**
- `cwd = input.cwd ?? profile.cwd ?? "."` (`subagents.ts:1032`). It is resolved inside the sandbox root, and a
  cwd outside the root is refused (`packages/core/src/sandbox.ts:860-861`).
- The recipe uses `new LocalSandbox({ mode: "local", root, inheritEnv: false })` (`index.mjs:58`).
  With `inheritEnv: false`, only `PATH`, `HOME`, the temp variables and the profile's `env` reach the child
  (`sandbox.ts:758-766`; `index.mjs:45-46`).

**Timeouts:**
- `timeoutMs = input.timeoutMs ?? profile.timeoutMs ?? runner.defaultTimeoutMs` (`subagents.ts:1033`).
  The default is `120_000` ms (`subagents.ts:411`). You can set it with
  `new CommandSubagentRunner({ defaultTimeoutMs, previewChars })` (`subagents.ts:128-131,1021-1024`).
- `LocalSandbox.run` uses the smaller of the command's timeout and the policy's `timeoutMs`, else 30 s
  (0 means no limit) (`sandbox.ts:759-760`).
- To cancel, pass `signal`, or call `SubagentSupervisor.cancel(id, reason)` (`index.mjs:79`).

**How it reads the result:**
- Status is `cancelled`, then `timed_out`, then `exitCode === 0 ? "succeeded" : "failed"` (`subagents.ts:1106-1110`).
- `SubagentRunResult` fields: `status, exitCode, stdout, stderr, timedOut, cancelled, durationMs, timeoutMs,
  summary, evidence{commandLine, stdoutPreview, stderrPreview, stdoutBytes, …}` (`subagents.ts:105-126`).
- Previews default to 4,000 characters (`subagents.ts:412`). Omega does not parse stdout. The recipe prints
  `result.stdout` (`index.mjs:178-179`).

**Durable sessions:**
- `new SubagentSupervisor({ store: new FileSubagentSessionStore(<root>/subagent-sessions.json) })`,
  with `.start()`, `.cancel()`, `.wait()` and `.dispose()` (`index.mjs:69-90`).
- The CLI equivalent is `omega subagent run --command … --arg … --task … --store … --json`
  (`index.mjs:121-122`).
- Crash recovery through `omega agent-mailbox` and `omega workers recovery-plan|apply-recovery`
  (`index.mjs:134-173`). Limits are at `README.md:248-252`.

## Cookbook 53: admit → run → review → merge → rest → patch-release-gate

Files: `examples/cookbook/53-delegated-worker-admission/{index.mjs,worker.sh,README.md}`.

**Imports:** `createOmegaCodeWorkerAdapterManifest` from `packages/code-worker-adapter/dist/index.js`
(`index.mjs:24`). Everything else runs through the CLI.

**Manifest:** `createOmegaCodeWorkerAdapterManifest({ name, command: "/bin/sh", args: [worker.sh],
capabilityRefs: ["code_edit","shell"] })` (`index.mjs:101-110`). Defaults: `runtimeKind: "code_worker"`,
`mode: "single_command"`, `taskDelivery: "stdin"`, `roles: ["implementer"]`
(`packages/code-worker-adapter/src/index.ts:275-278`).

**Stores** (relative to the project dir): `.omega/delegated-work.json`, `.omega/subagent-sessions.json`,
`.omega/delegated-worker-adapters.json`, `.omega/agent-mailboxes.json` (`index.mjs:30-35`).

**The pipeline, one CLI call per role** (each takes `--json`):

| Step | Command | Cite |
| --- | --- | --- |
| Admit | `delegated-work code-worker-admit <manifest> --task <trial> --cwd <repo> [--redaction-secret S] [--pass-env NAME] --out kit.json` | `index.mjs:115-127` |
| Run | `delegated-work run --command <kit.manifest.command> --arg … --task … --cwd <repo> --capture-patch --plan-id … --work-item-id … [--env K=V]` | `index.mjs:133-150` |
| Review | `delegated-work review <sessionId> --reviewer-id … --review-command … --review-command-status passed\|failed [--finding …] --check` | `index.mjs:163-178` |
| Merge | `delegated-work merge <sessionId> --review-record-id … --integrator-id … --merge-command … --merge-command-status … --rollback-ref git:<sha> --check` | `index.mjs:184-196` |
| Rest | `delegated-work rest <mergeId> --session-record-id … --review-record-id … --learning-artifact-ref lesson:… --check` | `index.mjs:201-211` |
| Gate | `delegated-work patch-release-gate <patchId> [--review-record-id] [--merge-record-id] [--rest-record-id] --check` | `index.mjs:215-225` |

**How roles hand off:** each step takes the previous step's record id from its `--json` output:
`session.id` → `review` → `record.id` → `merge` → `record.id` → `rest` → `record.id` → gate
(`index.mjs:229-242`).
- Admission produces 7 gates: manifest, lane_policy, redaction, delegated_work_execution, worker_pool_receipt,
  worker_pool_eval, no_forbidden_substrings. The kit is `ready` only when all 7 pass (`README.md:42-49,140`).
- Gate stages: `captured → review_pending → reviewed → merge_pending → merged → consolidated`.
  With `--check`, it exits 0 only at `consolidated` (`README.md:283`).
- Limits (`README.md:305-315`): admission is evidence, not a lock (`run --command` runs any command);
  review/merge **record** commands but never run them, so the lead runs its own check (`index.mjs:152-158`);
  `merge` applies nothing; raw worker stdout/stderr is stored unredacted in `.omega/subagent-sessions.json`; POSIX only.
- Stability: `@omega/code-worker-adapter` `.` and `./cli` are **experimental** (`release/export-stability.json:548-559`).

## omega-memory: storing and recalling short lessons

The pattern comes from cookbook 32 (`examples/cookbook/32-time-travel-and-expiring-lessons/index.mjs`).
- Imports: `failureMemoryFromToolResult, runAgent, tool` from `@omega/core`, and `FileMemoryStore,
  recordOperationalLesson, planExpiredPurge, purgeExpired` from `@omega/memory` (`index.mjs:14-22`).
  On npm, `@omega/memory` is `@future-agi/omega-memory`. It exports `recordOperationalLesson` through
  `src/index.ts` → `machinery.ts:47` → `memory-operational-lessons.ts`.
- Store: `new FileMemoryStore(join(dir, "memory.json"))`, one JSON file (`index.mjs:134`; `packages/memory/src/stores/memory.ts:3964`).
- **Store a lesson:** `recordOperationalLesson(store, { content, tags, importance, agentId, [ttlMs], [now],
  [workspaceId|ownerId|orgId|sessionId], [metadata] })` (`packages/memory/src/memory-operational-lessons.ts:65-102,162`).
  `agentId` is required; default TTL 14 days (`:56`); importance halved, capped at 0.5 (`:50-53`); tag
  `operational-lesson` always added (`:68`); an identical lesson refreshes the record (`outcome: "refreshed"`, `:105`).
  - The recipe makes `content` from a failed tool call with `failureMemoryFromToolResult(result)`, which gives an
    `AVOID: …` line (`index.mjs:115-124`).
- **Recall in a later run:** `store.search({ text, scopes: ["agent"], agentId, limit: 5 })`, then
  `hits.map(h => h.record.content)` (`index.mjs:128-131`). The recipe injects these as a
  "Lessons from earlier runs:" block in the agent's instructions (`index.mjs:97`). Expired lessons are skipped by
  recall (`packages/memory/src/stores/memory.ts:12763-12765`, cited at `README.md:204`).
- **Clean up:** `planExpiredPurge(store)`, then `purgeExpired(store)` (a dry run by default), then
  `purgeExpired(store, { apply: true })` (`index.mjs:154-156`).
- Limits (`README.md:253-257,262`): exact-text dedupe only; purge covers every agent in the store; `runAgent`
  does not record lessons by itself; only one process's writes are serialized.
- Cookbook 53 also passes `--learning-artifact-ref lesson:…` to `rest`, but that is a label on a record, not a memory
  write (`53-…/index.mjs:206`).

## Model providers

**Built-in (native) providers:**
- `anthropic` (alias `claude`): key `ANTHROPIC_API_KEY`, transport `anthropic-messages`, default model
  `claude-opus-5-5`, model env `OMEGA_ANTHROPIC_MODEL` (`packages/core/src/model-registry/builtin-providers.ts:385-413`).
  - `createProviderFromModel` also accepts `ANTHROPIC_AUTH_TOKEN` and `ANTHROPIC_BASE_URL`
    (`packages/core/src/models.ts:7108-7112`).
- `openai` (aliases `gpt`, `codex`): key `OPENAI_API_KEY`, Responses API, model env `OMEGA_OPENAI_MODEL`
  (`builtin-providers.ts:393-423`).

**OpenAI-compatible vendors** (provider table `builtin-providers.ts:37-367`, with `apiKeyEnv` and `modelEnv` for each):

| Vendor | Key env | Model env | Cite |
| --- | --- | --- | --- |
| deepseek | `DEEPSEEK_API_KEY` | `OMEGA_DEEPSEEK_MODEL` | `builtin-providers.ts:79-85` |
| nvidia (aliases `nim`, `nemotron`) | `NVIDIA_API_KEY` | `OMEGA_NVIDIA_MODEL` | `builtin-providers.ts:128-135` |
| google / gemini | `GEMINI_API_KEY` (alias `GOOGLE_API_KEY`) | | `models.ts:6889-6890` |
| groq | `GROQ_API_KEY` | | `builtin-providers.ts:49-53` |
| openrouter | `OPENROUTER_API_KEY` | | `builtin-providers.ts:58-62` |
| xai | `XAI_API_KEY` | | `builtin-providers.ts:68-72` |
| mistral | `MISTRAL_API_KEY` | | `builtin-providers.ts:88-92` |
| qwen | `DASHSCOPE_API_KEY` | | `builtin-providers.ts:97-101` |
| ollama | keyless, `localhost:11434/v1` | | `builtin-providers.ts:349-356` |
| lmstudio | keyless, `localhost:1234/v1` | | `builtin-providers.ts:358-367` |

The same table also covers together, fireworks, cerebras and others.

- **`createProviderFromModel("vendor:model")`** builds a provider from a string and reads the key from the vendor's
  env variable (`models.ts:7036-7045`).
  - Hand-written routes exist for openai, google/gemini, groq, openrouter, xai/grok, deepseek and mistral
    (`models.ts:6887-6896`).
  - Other vendors (for example `nvidia:`) are resolved from the models.dev snapshot (`models.ts:7138-7140`). The
    nvidia entry there uses `NVIDIA_API_KEY` (`model-registry/models-dev-providers.ts:152`).
  - A bare model string with no prefix means OpenAI (`models.ts:7038-7040`).
- **Generic OpenAI-compatible endpoint:** the `ChatCompletionsCompatibleProvider` class ("any OpenAI-compatible
  `/chat/completions` endpoint", `models.ts:1059-1067`) or the `chatCompletionsModel(options)` helper
  (`framework.ts:4349`). The `openai-compatible:<model>` prefix (with `OMEGA_LIVE_BASE_URL`, `OMEGA_LIVE_API_KEY`)
  exists only in the cookbook **testing** helper (`packages/core/src/testing/live-model.ts:119-120,144-145`);
  in `createProviderFromModel`: not found.
- Cookbook live-mode variables (`testing/live-model.ts:28-36`): `OMEGA_LIVE_MODEL`, `OMEGA_LIVE_VERTEX`,
  `OMEGA_LIVE_BASE_URL`, `OMEGA_LIVE_API_KEY`, `OMEGA_VERTEX_CREDS`, `OMEGA_VERTEX_PROJECT`,
  `OMEGA_VERTEX_LOCATION` and `OMEGA_VERTEX_MODEL`. The vendor key table is at
  `docs/public-docs/how-to/models/run-the-cookbook-on-your-provider.md:128-137`.

**Fallback provider:** there are two documented ways.
1. `modelRouter({ id, providers: [primary, backup] })`. When a route throws, the same request goes to the next route
   (`docs/public-docs/how-to/models/fall-back-between-models.md:37-76`). The doc's example uses
   `createProviderFromModel("openai:gpt-4o-mini")` as primary, wrapped in `createRetryingModelProvider`, and
   `createProviderFromModel("anthropic:claude-sonnet-4-6")` as backup.
2. `withModelFallbacks(primary, [fallbacks], { shouldFallback?, onFallback? })` (`packages/core/src/model-fallbacks.ts:84-88`,
   exported at `packages/core/src/index.ts:1034-1036`).
   - By default it falls back only on transient errors (`isTransientModelError`). Errors such as 400/404 do not
     trigger fallback.
   - It throws `ModelFallbackError` when every provider fails (`model-fallbacks.ts:57-82`).
   - No fallback once a stream has emitted an event (`model-fallbacks.ts:80-82`).
- A fallback provider set by an environment variable: not found.

## Logging / run event stream

- **Trace sinks** (`packages/core/src/tracing.ts`): `InMemoryTraceSink` (l.46), `ConsoleTraceSink` (l.94) and
  `CompositeTraceSink` (l.112). `FileTraceSink` is at `packages/core/src/file-trace-sink.ts:45`.
  - `FileTraceSink` writes **one JSON array file**, one event per line, under a lock. It is not plain JSONL
    (`file-trace-sink.ts:28-43`).
  - Each `TraceEvent` is `{ id, traceId, runId, kind, timestamp, data }`. `TraceSink` is any object with
    `record(event)` (`packages/core/src/types.ts:2682-2693`). A custom sink that appends timestamped lines to
    `runs/<file>` therefore needs only that one method.
  - The runtime accepts `trace?: TraceSink` (`packages/core/src/runtime.ts:1718`). Recipe 52 passes `trace` to the
    subagent runner (`52-…/index.mjs:63-65`).
- **Env vars** (`packages/core/src/default-trace-sink.ts:260-300,393-399`): `OMEGA_TRACE_FILE=<path>` makes the
  default sink a `FileTraceSink`; `OTEL_EXPORTER_OTLP_(TRACES_)ENDPOINT` enables OTLP; `OMEGA_TRACE_EXPORT_MODE=off`
  turns export off and refuses if the file/OTLP variables are also set.
- **Workflow event stream:** the runner's `onEvent` handler receives every workflow event (for example
  `workflow.step.finished`, `workflow.checkpointed`) and is awaited (`packages/core/src/framework.ts:764-768`).
  Recipe 39 uses it to write JSONL (`index.mjs:128-135`).
- CLI runs persist to `.omega/runs.sqlite` (recipe 41) and `.omega/*.json` stores (recipe 53). A built-in
  "timestamped lines in a `runs/` folder" feature: not found.

## Tests

**Test command for each package** (each package's `package.json` `scripts.test`):
- core: `vitest run` over `src/**/*.test.ts`, with setup files `vitest.setup.ts`, `vitest.home-guard.ts` (`packages/core/vitest.config.ts:5,17`).
- memory: `vitest run`, with `pool: "threads"` pinned (`packages/memory/vitest.config.ts:5,26`).
- sdk: `pnpm run build && node --test scripts/build.test.mjs scripts/dist-import.test.mjs && vitest run`
  (`packages/sdk/package.json`).
- code-worker-adapter: `vitest run` (`packages/code-worker-adapter/package.json`; config `vitest.config.ts:8`).
- Root: `pnpm test` runs every package except cli and hub, excluding `**/*.live.test.ts`, then hub, then cli, then
  demos (`package.json:25`).
- Run one package with `pnpm --filter @omega/core test`.
- Cookbook: run one recipe with `node --test examples/cookbook/39-crash-safe-workflow/index.test.mjs`
  (`index.test.mjs:1`), or all recipes with `pnpm docs:cookbooks` → `node examples/cookbook/run-all.mjs`
  (`package.json:56`). Recipes need `pnpm install && pnpm build` first (`41-…/README.md:21`).

**Quarantined or skipped tests:**
- core excludes `src/memory-product-parity.test.ts`, `src/memory-suite-health.test.ts` and
  `src/summary-buffer-audit.test.ts`, tracked in issue #253 (`packages/core/vitest.config.ts:6-15`).
- memory excludes `src/backends/memory-backend-catalog-docs.test.ts` and `src/compat/mem0.red5.test.ts`, tracked in
  issue #255 (`packages/memory/vitest.config.ts:6-14`).
- sdk and code-worker-adapter have no exclude list (`vitest.config.ts:8` in each).
- **Discrepancy:** issues #248–#260 cite a `test/quarantine.json` per package and an `OMEGA_TEST_QUARANTINED=only` env
  flag, with much larger counts (core 72, memory 18). Searching this `main` checkout for `quarantine.json` and for
  `OMEGA_TEST_QUARANTINED` found neither.
- Inline skips in core/memory/sdk/code-worker-adapter sources (grep count): 257 `describe.skipIf`, 154 `it.skipIf`, 40 `it.skip`, 4 `it.todo`; no central list.

**Issues #248–#260** (read from the public github.com pages: all are issues, no labels, opened 2026-12-15;
open/closed state was not visible in the fetched text):
- #248 Fix quarantined agent-harness tests (10 files): `src/agent/run-attempts.test.ts`, `src/agents/delegation.test.ts`, ….
- #249 Fix quarantined agent-server tests (21): triage `local-deploy-key-hardening` and `receipt-change-scope-auth` first.
- #250 Fix quarantined bench tests (1): `memory-eval-arm-reachability`, where some `MemoryRetrievalPolicy` fields can't be set from the CLI.
- #251 Fix quarantined cli tests (107): flags `live-controller.test.ts`, which kills outside process groups on Linux.
- #252 Fix quarantined computer-use-provider tests (8): `desktop-ux-r*` docs and UX wording checks.
- #253 Fix quarantined core tests (72): note on `security-redteam.test.ts`; `subagents.test.ts` is quarantined on linux and darwin.
- #254 Fix quarantined managed-client tests (1): `client.test.ts` surface lock is missing `memory.dream`.
- #255 Fix quarantined memory tests (18): for example `memory-backend-catalog-docs`, `mem0.red5`, `cplus-off-byte-identity`.
- #256 Fix quarantined studio tests (23): e2e `page-token`, `project-manifest`, `caller-guard-env-fd`, ….
- #257 Fix quarantined studio-adapter-bridge tests (8): `asgi`, `asgi-stream`, `postgres-provision-ca`, `trace-relay`, ….
- #258 Fix quarantined studio-adapter-omega-agents tests (1): `output-truncation` at the model output limit.
- #259 Fix quarantined studio-ui tests (4): chat-noun census, transcript, failure-retry, home card styles.
- #260 Fix quarantined workflow-graph-provider tests (2): `approval-resume`, `approvals` (checkpoint handling).

## Gotchas

- **Node version:** all four npm packages declare `"node": ">=22.18.0"` (`npm:core/package.json:344`,
  `npm:sdk/package.json:27`, `npm:memory/package.json:115`, `npm:cwa/package.json:27`). CI installs
  `"22 >=22.15.0"` (`.github/workflows/ci.yml:37` and others), lower than the published engines. The workspace
  `packages/code-worker-adapter/package.json` has no `engines` field; the published one does. pnpm is pinned to
  `pnpm@10.12.1` (`package.json:120`).
- **ESM only:** every package is `"type": "module"` (`npm:*/package.json:6`), and every `exports` entry has only
  `types` and `import` conditions, with no `require` (`npm:core/package.json` exports;
  `npm:cwa/package.json:7-16`). CommonJS `require()` support: not found. The root repo is also `"type": "module"`
  (`package.json:6`).
- **Experimental or unstable** (`release/export-stability.json`; tier meanings at l.4-8): core `./workflow`,
  `./framework`, `./subagents`, `./learning` subpaths are **experimental** (root `.` and `./testing` evolving);
  sdk `.` is **stable**; memory `.` evolving, `./event-log` and `./extract` experimental (`:17-29`);
  code-worker-adapter `.` and `./cli` experimental (`:548-559`); the programmatic code-worker command is
  experimental (`:502-504`); CLI families are classified in `scripts/docs/cli-experimental-families.json` (`:10-12`).
- Workflow resume re-runs the in-flight step, so make tools idempotent (39 `README.md:286-287`).
  `maxSupersteps` defaults to 64 (`README.md:295`).
- The CLI worker can't run your tool code: declared tools are stubs (41 `README.md:255`).
- Subagent/worker stdout and checkpoints are stored in plain text (39 `README.md:291`; 53 `README.md:310`).
- Recipes 41/52/53 strip `OMEGA_*`, `OTEL_*` (and `GIT_*`) and use a private `HOME` for CLI children (`41-…/index.mjs:30-33`, `52-…/index.mjs:101-106`, `53-…/index.mjs:42-45`).
