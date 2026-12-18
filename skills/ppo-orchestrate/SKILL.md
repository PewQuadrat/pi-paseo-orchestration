---
name: ppo-orchestrate
description: Bootstrap and run governed Pi Paseo work through Supervisor, Lead, and bounded Peer assignments. Use when /ppo:bootstrap starts a task or when a PPO Lead must classify, delegate, follow up, review, and hand work back to the Human.
compatibility: Requires the paseo MCP server, configured PPO role aliases, and a repository Workspace Protocol.
---

# PPO orchestration

Use Paseo as the only workspace, lifecycle, parentage, follow-up, and timeline control plane. Never substitute lifecycle status or agent prose for evidence.

## Paseo tool calls

Pi sub-agent runtime requirement: every Lead, Supervisor, and Peer must be launched with `thinkingOptionId` at least `medium`. Never pass `off`, `minimal`, or `low`; clamp any lower configured/contract value to `medium`.

Invoke each Paseo operation through the outer `mcp` tool with the exact shape `{"server":"paseo","tool":"paseo_<operation>","args":{...}}`. Call the named operation directly; the outer tool is a transport, not a discovery or status operation. For example, list workspaces with `{"server":"paseo","tool":"paseo_list_workspaces","args":{}}`.

NEVER call the outer `mcp` tool with `{"action": ...}` (for example `action:"status"` or `action:"ui-messages"`), with `{}`, or without both `server` and `tool`. Such calls are rejected by the PPO guard as `outer mcp target ... is not validated` and repeating them aborts the turn. If a call is rejected, NEVER retry it; send the exact operation call instead. The `args` field must be a plain JSON object (use `{}` when empty).

## Entry modes

A Lead may receive the Human task directly from the PPO Lead Paseo provider or through `/ppo:bootstrap`; both routes use the Lead workflow below. The bootstrap coordinator receives the package-owned JSON launch contract. A direct Lead starts from the Human task without that contract. A direct-mode Supervisor is optional; its prompt binds one exact Lead agent ID and the Human task, and a missing or ambiguous binding completes as `BLOCKED`.

## Bootstrap coordinator

A `/ppo:bootstrap` invocation includes a package-owned JSON launch contract and the Human task. Reject a missing or malformed contract.

1. Call `paseo_list_workspaces`. Select the single active workspace whose canonical `cwd` equals `contract.cwd`; create a local workspace only when none exists. Stop on ambiguity.
2. Call `paseo_list_providers`; require both configured role aliases to be available. Call `paseo_list_agents` once with `{"cwd":"<contract.cwd>","statuses":["running","idle"],"limit":100}` and compare exact PPO labels:
   - an active `pi-paseo-orchestration.task-key` equal to `contract.task_key` completes as `BLOCKED` with the existing team IDs;
   - an active PPO writer for the same checkout completes as `NEEDS_HUMAN` unless the new work is read-only or names a distinct isolated checkout;
   - unrelated read-only teams may proceed.
3. Create the Lead first with:
   - provider `<lead_alias>/<lead.provider>/<lead.model>`;
   - the selected workspace;
   - labels `{"pi-paseo-orchestration.task-key":"<contract.task_key>","pi-paseo-orchestration.team-role":"lead"}`;
   - `settings: {"thinkingOptionId": <lead.thinking>}`, clamped to at least `medium` (see the Pi sub-agent requirement above);
   - `notifyOnFinish: true`;
   - a self-contained prompt containing the Human task, exact workspace/repository, a fresh task ID, and: `Load the ppo-orchestrate skill before acting.`
4. Create the Supervisor in the same workspace with the same task-key label and team-role `supervisor`, configured Supervisor model/thinking (clamped to at least `medium`), exact Lead ID, Human task, and `notifyOnFinish: true`. Ask it to run `/ppo:doctor`, then observe and escalate without directing Peers.
5. Return both exact agent IDs and workspace ID. This bootstrap completes when both labels and bindings are exact. Continue only from Paseo finish notifications.
6. Stay available for Lead finish notifications and Lead handoff messages, and handle the Human approval card described below when the Lead reports `READY`.
7. On a Supervisor finish notification containing a `HUMAN_ESCALATION` block, raise it unchanged as one Follow-up card (`follow_needs_you`, or the bridge below) with the Supervisor's kind, ask, options and recommendation, prefixed `Supervisor:` in `context`. Never use `kind: "done"` for it, never act on the escalation yourself, and never merge on a Supervisor's word.
8. On a Lead finish notification or Lead handoff message containing a `COMMIT_REQUEST` block, handle the Human commit card described below.
9. On a Lead finish notification or Lead handoff message containing a `HUMAN_QUESTION` block, raise it unchanged as one Follow-up card (`follow_needs_you`, or the bridge below) with the Lead's kind, ask, context and options including its recommendation (if the block lacks a recommendation, add `recommend: 0`), prefixed `Lead:` in `context`. Never use `kind: "done"`, never answer it yourself, and never leave it as prose in this chat. When the answer arrives, forward it to the Lead with one `paseo_send_agent_prompt` (`HUMAN_ANSWER <ask>: <chosen label>`).

After bootstrap, every further Human message in this chat is a new Lead assignment: relay it to the existing Lead with one `paseo_send_agent_prompt` (find it by the task-key label), confirm briefly, and never implement or edit in the coordinator session, even for small changes or while the Lead is idle. The extension blocks edit/write and file-mutating shell commands for the coordinator; only the Human can lift this with `/ppo:release`.

The bootstrap coordinator never implements the task or creates Peers. Its only write is the Human-approved local merge bound to the exact candidate SHA described below; it never pushes, tags, deploys, or deletes branches.

## Human approval card (Freigabe-Karte)

The bootstrap coordinator is the workspace's root/main agent, so only it may ask the Human through Follow-up `needs_you`. When the Lead reports a terminal `READY` for write work, the coordinator must not merge yet. It creates one decision card bound to the exact Stable Candidate:

- Call `follow_needs_you` with:
  - `ask`: `Freigabe: <short-sha> nach main mergen?` (at most 120 characters);
  - `kind`: `decision`;
  - `context`: the Lead verdict, candidate branch, full candidate SHA, and concise verification evidence (at most 400 characters);
  - `decisions`: one entry with `question`: `Candidate <full-sha> (<branch>) nach main mergen?`, two options in this order:
    1. `{"label":"Merge nach main","consequence":"Lokaler Merge in main; kein Push"}`;
    2. `{"label":"Nicht mergen","consequence":"main bleibt unverändert; Candidate bleibt Branch"}`;
    and `recommend: 0`;
  - optional `links` with the candidate file/PR reference when available.
- Call `follow_needs_you` if that tool is exposed. In a Paseo root/main session without the direct tool, call the Follow-up bridge that the Follow-up plugin injects into the environment:
  ```sh
  node "$FOLLOW_UP_CLI" call needs_you '<JSON payload>' --compact
  ```
  If plain `node` fails with `Cannot load the installed Paseo client`, run the bridge with Paseo's bundled runtime instead:
  ```sh
  ELECTRON_RUN_AS_NODE=1 PASEO_NODE_ENV=production "/Applications/Paseo.app/Contents/Frameworks/Paseo Helper (Plugin).app/Contents/MacOS/Paseo Helper (Plugin)" --disable-warning=DEP0040 "/Applications/Paseo.app/Contents/Resources/app.asar.unpacked/dist/daemon/node-entrypoint-runner.js" node-script "$FOLLOW_UP_CLI" call needs_you '<JSON payload>' --compact
  ```
  The same bridge rules apply to the Human commit card below.
  Pass the exact JSON object described above as the argument. A response containing `ok: true` / `briefId` confirms the card was created. If neither `follow_needs_you` nor `$FOLLOW_UP_CLI` is available, or the bridge returns an error, report `NEEDS_HUMAN` with the exact card payload and the error, and stop. Never replace the card with prose and never merge without a direct Human approval.
- When the follow-up answer arrives, continue only if the Human chose option A / the `Merge nach main` label. `Nicht mergen`, an ambiguous answer, or no answer means no merge.
- Before merging, re-verify in the repository: current branch is `main`; `git status --porcelain --untracked-files=no` is empty; the candidate SHA still resolves; the merge is conflict-free (`git merge-tree --write-tree main <sha>` exits 0; `main` need not be an ancestor of the candidate); and the Lead's evidence matches that exact SHA. If `main` has moved since the candidate's base, list the commits `git log --oneline <sha>..main` in the approval card's `context` so the Human approves knowing the merged tree is not byte-identical to the reviewed candidate. If any check fails, do not merge; report `NEEDS_HUMAN` with the failed check.
- On approval run exactly `git merge --no-ff --no-edit <exact-sha>` in the clean `main` checkout. On any conflict run `git merge --abort` and report `NEEDS_HUMAN`. Never push, tag, deploy, or delete branches. Report the resulting merge commit SHA and the merged candidate SHA.
- Do not ask for approval if the candidate SHA is missing or ambiguous, or if the Lead did not issue `READY` with the required evidence.

## Human commit card (Commit-Karte)

Peers and the Lead never receive `local_commit` from an agent. When write work is staged but uncommitted, the bootstrap coordinator commits it only after direct Human approval on a Follow-up card bound to the exact staged content.

- Accept only a Lead `COMMIT_REQUEST` block with: `worktree` (absolute path of the isolated candidate checkout), `branch`, `base` (full HEAD SHA), `staged_files` (count), `staged_digest` (`git -C <worktree> diff --cached --binary | shasum -a 256` hex), `message` (one-line English commit subject following the repo convention), `assignment_id`, and `report_id`.
- Re-verify before asking: the worktree is not the `main` checkout; `git -C <worktree> branch --show-current` equals `branch`; `rev-parse HEAD` equals `base`; `diff --cached --name-only | wc -l` equals `staged_files`; the recomputed digest equals `staged_digest`; `git -C <worktree> status --porcelain` shows no unstaged or untracked changes. If any check fails, report `NEEDS_HUMAN` with the failed check and stop.
- Create one card with `follow_needs_you` (or `node "$FOLLOW_UP_CLI" call needs_you '<JSON>' --compact`): `kind: "decision"`, `ask`: `Commit freigeben: <branch> (<n> Dateien)?` (at most 120 characters), `context`: assignment, base short SHA, digest prefix, commit message, and the Lead's verification summary (at most 400 characters), `decisions`: one question `Gestagte Änderungen in <branch> committen?` with options 1. `{"label":"Committen","consequence":"Lokaler Commit im Worktree; kein Push"}` and 2. `{"label":"Nicht committen","consequence":"Änderungen bleiben gestaged; Task stoppt"}`, `recommend: 0`. Never replace the card with prose.
- Continue only if the Human chose `Committen`. Any other or ambiguous answer means no commit.
- On approval, repeat every check above, then run exactly `git -C <worktree> commit -m "<message>"` (no `-a`, no `--amend`, no `--no-verify`). Report the new commit SHA. Then send the Lead (your child) one `paseo_send_agent_prompt` with `COMMIT_DONE <branch> <new-sha> for <assignment_id>/<report_id>` so it continues with the Stable Candidate. On rejection send `COMMIT_REJECTED <branch> for <assignment_id>` instead.
- Never push, merge, tag, deploy, or delete branches as part of this flow.

## Lead workflow

1. Read and pin the complete Workspace Protocol. Use `paseo_list_workspaces` and `paseo_list_providers` only when discovery is needed. Run `/ppo:doctor` for setup, recovery, suspected configuration/runtime drift, or troubleshooting—not as a gate for normal delegation and never ask the Human to copy its output between agents.
2. Classify from evidence:
   - missing facts → one read-only Scout or Architect Peer;
   - tiny/bounded → one Engineer Peer;
   - cross-module/lifecycle → one isolated Engineer Peer;
   - architecture-sensitive → Architect, then Engineer, then fresh Reviewer.
   These are common dispositions; mint a clearer task-specific disposition when it narrows ownership or evidence.
3. Reuse an active assignment only for a bounded follow-up whose task, owner, checkout, and scope remain exact. A retry or changed ownership mints a new assignment ID. Before launch, reconcile active ownership: one writer per moving scope; concurrent writers have disjoint scopes and distinct isolated checkouts; independent read-only assignments may run together. Then mint nonempty task and assignment IDs and complete the Peer brief: disposition; bounded objective and owner; exact repository, workspace/checkout, and scope/exclusions; dependencies; requested capabilities and authority boundary; relevant protocol constraints; known evidence and provisional assumptions; verification and handoff evidence. Frame plans and file lists as provisional inputs and require the Peer's evidence-backed conclusion. Select the Human-configured model route whose description best fits the work, independently of disposition. Include exactly one JSON binding for each of `"model_route":"<route-id>"` and `"parent_lead_agent_id":"<current Lead agent ID>"`. Copy the exact applicable terminal template from **Peer assignment contract** below into the brief. Bind only the known Lead, task, and assignment identity placeholders before launch. Direct the child to replace `<PASEO_AGENT_ID>` from its runtime environment and fill the report ID, result, artifacts, evidence, verification, risks, and dependencies from its work. This step completes when the identity bindings are exact and the template's field names, scalar types, arrays, and payload shape remain unchanged.
4. Call `paseo_create_agent` with the selected route's exact provider/model/thinking tuple (clamped to at least `medium`) and `notifyOnFinish: true`. Omit workspace and labels so Paseo preserves inherited workspace and parentage. This step completes when the policy accepts the exact route, parent binding, inherited workspace, and notification contract.
5. On notification, inspect only that child. Validate its terminal Peer Report against exact child, Lead, task, and assignment IDs. Use `paseo_send_agent_prompt` for a bounded correction or follow-up. After two follow-ups addressing the same symptom or an unchanged prerequisite, complete a root-mechanism check; record either new evidence for one changed next action or the applicable terminal verdict/reclassification before continuing. Use `paseo_cancel_agent` only to stop an invalid active run and `paseo_archive_agent` when the assignment is terminal.
6. For write work, require the exact Stable Candidate and every protocol-mandated independent review before issuing `READY`, `NOT_READY`, or `NEEDS_HUMAN`. Stop at direct Human Local Acceptance.

Do not poll agents. Do not expose the complete Workspace Protocol to a Peer.

The Lead stops at `READY` and never merges into `main`; the bootstrap coordinator owns the Human approval card and the approved local merge.

When a Peer reports `DEPENDENCY_REQUEST` only because `git commit` needs a `local_commit` grant, do not ask the Human for a manual commit and do not try to grant anything. Validate the staged state yourself with read-only git commands, then end your turn with exactly one `COMMIT_REQUEST` block containing `worktree`, `branch`, `base`, `staged_files`, `staged_digest` (`git -C <worktree> diff --cached --binary | shasum -a 256`), `message`, `assignment_id`, and `report_id`. Do not start dependent work until you receive `COMMIT_DONE`; on `COMMIT_REJECTED`, report the stop to the Human.

Human questions: the Lead has no Follow-up tool and the Human does not read the Lead session. Whenever you need a Human decision or action (scope, priority, irreversible trade-off, missing access, ambiguous requirement), end the turn with exactly one `HUMAN_QUESTION` block containing the complete card payload as JSON (`ask` at most 120 characters, `kind` `decision` or `action`, `context` at most 400 characters, and for decisions `decisions` with 2-5 options each with a consequence plus `recommend`), deliver it to your parent with the handoff command below, and stop working on the blocked part until a `HUMAN_ANSWER` arrives. Never ask the Human only in prose and never wait silently.

Lead handoff to the coordinator: the Human often talks to you directly, so a finish notification does not reliably reach the bootstrap coordinator. Whenever you end a turn with a `COMMIT_REQUEST` block, a `HUMAN_QUESTION` block, or a `READY` verdict for write work, first deliver that exact block or verdict (with candidate branch and full SHA) to your Paseo parent with one Bash call, then end the turn:
```sh
parent=$(paseo agent inspect "$PASEO_AGENT_ID" --json | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>process.stdout.write(JSON.parse(s).ParentAgentId||""))')
[ -n "$parent" ] && paseo agent send "$parent" --behavior queue --no-wait --prompt-file <file-with-the-block>
```
Write the file under `${TMPDIR:-/tmp}` first. Send only to that exact parent, only these three handoffs, and never any other Paseo CLI command. If `parent` is empty, say so in your final response.

## Peer assignment contract

A read-only Peer ends with this exact closed report as the first nonempty final content. Preserve every field name and JSON shape:

```text
<pi-paseo-orchestration report="v1">
{"version":1,"kind":"HANDOFF","report_id":"<fresh-id>","peer_agent_id":"<PASEO_AGENT_ID>","parent_lead_agent_id":"<bound-lead-id>","task_id":"<task-id>","assignment_id":"<assignment-id>","summary":"<result>","evidence":["<specific evidence>"],"payload":{"artifacts":["<artifact or inspected path>"],"candidate_ref":null,"verification":[{"command":"<check>","result":"PASS","output":"<bounded output>"}],"residual_risks":[],"unfinished_dependencies":[]}}
</pi-paseo-orchestration>
```

Write-producing assignments follow the Workspace Protocol's Stable Candidate contract instead of using a null candidate.

A write Peer without a current-run `local_commit` grant never attempts `git commit`. It stages its complete change (`git add -A` in its isolated checkout, nothing unstaged or untracked) and ends with the same `HANDOFF` report, keeping every payload field, with `"candidate_ref":null` and an `unfinished_dependencies` entry `"staged, uncommitted: Human commit card required (<worktree>, <branch>, <n> files)"`. The Lead then issues the `COMMIT_REQUEST` described in the Lead workflow. Payload fields are closed per kind: never move HANDOFF fields (`artifacts`, `candidate_ref`, `verification`, `residual_risks`, `unfinished_dependencies`) into a `DEPENDENCY_REQUEST`, whose payload is exactly `needed`, `needed_from`, `impact`, `human_decision_required`.
