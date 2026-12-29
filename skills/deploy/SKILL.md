---
name: deploy
description: >-
    How deployment to Skyr works: pushing to the skyr git remote, environments
    and the deployment lifecycle, pushing a deployment for approval and
    approving or rejecting one, rolling a deployment back, exposing pods to
    the internet (networks, gateways, ports, DNS zones), private networking,
    sharing networks, gateways and disks across repositories, first-party
    plugin capabilities, approving the held deletion of a durable resource,
    checking rollout status
    and incidents, and reaching into a running pod (port forwarding, running a
    command or a shell in a container). Use when deploying to Skyr, wiring a
    repository to a Skyr instance, exposing a service publicly, connecting
    private networks, protecting an environment behind approval, rolling back a
    bad deployment, approving a deletion a teardown is waiting on, debugging a
    rollout, or getting a shell inside a deployed container.
---

# Deploying to Skyr

Skyr is a Git-native infrastructure orchestrator: a repository of SCL
configuration *is* the deployable unit, and pushing it to a Skyr git remote
*is* the deployment action. There is no separate plan/apply step and no
deploy command — Skyr converges reality to whatever the pushed commit
declares. This skill describes how that works: the lifecycle, what the
first-party plugins can build (with complete examples), and how to observe
and debug a rollout. Authoring the SCL itself — syntax, types, modules,
`Package.scle` — is the `scl` skill's territory.

Examples use `skyr.foo` as the instance host; if the user's repository
deploys to a different Skyr instance, substitute that instance's host.

`skyr run` is temporarily unavailable: the local container backend has been
removed. Validate locally with `skyr check` and `skyr test`, then push to Skyr
to deploy resources.

## Mental model

- The hierarchy is **Organization → Repository → Environment → Deployment**.
  An environment is a git branch or lightweight tag (`main`, `tag:v1.0`).
  Push a commit directly, not an annotated or signed tag. A deployment is one
  commit of that environment. Deployment QIDs spell the whole chain:
  `acme/shop::main@a10fb43f…` (`/` org/repo, `::` env, `@` commit).
- `git push skyr main` is the deploy. Skyr evaluates `Main.scl` at the repo
  root, builds the resource dependency graph, and creates/updates/destroys
  resources until reality matches. Pushing a new commit to the same branch
  rolls the environment forward; resources shared between old and new config
  are *adopted* (ownership transfers), not recreated.
- **An edge comes from using another resource's outputs** — either building a
  resource's inputs from them, or gating its declaration on them
  (`if (flag.value) Container.Pod({...})` for a `Knob.Toggle`). There is no
  `depends_on`; both kinds are worked out for you, and SCL's
  `with (a) B({...})` writes the edge explicitly where neither flow carries it
  (the `scl` skill covers it). Edges order creation and,
  reversed, teardown: nothing is destroyed while something depending on it is
  still there.
- **Every branch environment has two refs.** `a` is the environment itself;
  `deploy/a` is where a deployment is pushed *for approval* — evaluated
  continuously against live state, applying nothing, until somebody approves it
  (see the approval section below). `deploy/a` follows `a` whenever nothing is
  pending, so after a `git fetch skyr` the diff `skyr/a..skyr/deploy/a` is
  exactly what is under review, and empty when nothing is. Branch names under
  `deploy/` — and the bare name `deploy` — are reserved and cannot be
  environments; tags have no proposal ref.
- An empty repository opens on a virtual `main` with no deployment or Git ref.
  The first branch pushed, including a push for approval, becomes the **primary
  environment**. Existing repositories without a selection prefer `main`, then
  another available environment. You can choose a different branch or tag
  in repository settings (`repository:Update` plus viewing the selected
  environment). This never deploys or tears anything down. On instances with
  source retention enabled, you can still fetch the primary after teardown:
  branches retain their ordinary and `deploy/` refs, tags only their tag ref.
  Source is the last actual head, not a
  newer unapproved proposal; a never-deployed primary retains its initial
  proposal even after withdrawal. That ordinary branch ref is retained source,
  not proof it was deployed. A pending proposal still wins under `deploy/`.
  Redeploying after every deployment/proposal is down still needs
  `environment:Create` plus the push permission; retention grants no authority.
- Deleting a ref tears the environment down:
  `git push skyr --delete feature-x` destroys everything that environment
  owns except **sticky** resources (such as `Artifact.File`), in dependency
  order. Deletion starts on the next reconciliation
  tick even after repeated failures built up a long retry backoff; approval
  likewise does not inherit a proposal's backoff. If a deployment was failing
  only because its resources were failing, their recovery triggers a fresh
  pass promptly so its incident closes without waiting out the backoff.
  A **durable** resource is the exception: its destruction is *held* until an
  authorized principal approves that particular deletion. Teardown does not
  finish until all held deletions are approved (see "Durable resources: deletion
  waits for approval"). A primary ref reappears on the next fetch with retained
  source, without redeploying; choose a different primary to stop retaining it.
- **Rolling back is a first-class operation**, not a git manoeuvre: every
  deployment records which one preceded it, and `skyr deployments rollback <env>`
  redeploys that predecessor's commit as a *new* deployment. A deployment with
  no recorded predecessor is inert, and rolling *it* back tears the environment
  down — see the rollback section below before running it.
- Deleting a whole **repository, organization, or account** goes further than a
  ref: `skyr repo delete`, `skyr org delete <org>`, and
  `skyr auth delete-account` tear down every environment involved, then
  **permanently** erase the entity's data — one-way, no undo, gated behind
  typing the entity's exact name to confirm. This teardown also destroys sticky
  resources, including those left by previously deleted environments, under the
  same approval and dependency rules as other resources, and erases all stored
  files. The entity stays visible with a
  `deleting` status until the purge finishes; while `deleting` it accepts reads
  but no pushes or other changes. Deleted user and org names are retired for
  good; a deleted repository's name frees up for reuse.
- Every resource has a **region** (a metro label like `"stockholm"`), part of
  its identity, defaulting to the repository's region. Region-placeable
  resources take a `region: Str?` input; changing it is destroy + create.

## Wiring a repository

Deployment needs three things: the CLI (for inspection, not for deploying),
an authenticated identity, and a git remote pointing at the instance.

- **CLI**: `curl -fsSL https://dl.skyr.cloud/install.sh | sh` installs
  `skyr` to `~/.local/bin`. `skyr --version` confirms.
- **Identity** is a Skyr username plus a registered SSH key — the same key
  authenticates both git pushes and CLI sessions. `skyr auth whoami` shows
  the current session; `skyr auth signin --username <u> --key <path>` starts
  one. `skyr auth signup --username <u> --email <e> --region <r>` creates a
  brand-new account and registers the key — that mints a real account, so
  whether (and as whom) to sign up is the user's decision, not a setup step
  to run through.
- **Org and repo** exist server-side before the first push:
  `skyr org create acme --region stockholm`, then `skyr repo create shop`
  (region defaults to the org's; a `--deployment-role` defaults to the org's
  all-access `Super` role).
- **Remote**: plain SSH at the instance host, authenticated by the
  registered key, with your username as the SSH user — the scp-style
  remote that `skyr repo create` prints and the repository's web UI page
  shows (an `ssh://<user>@<host>:<port>/<org>/<repo>` URL instead when the
  instance's SSH endpoint is on a non-default port, which scp-style syntax
  cannot carry):

  ```sh
  git remote add skyr alice@skyr.foo:acme/shop
  git push skyr main
  ```

The CLI infers org/repo from the `skyr` remote (falling back to `origin`)
and usually the environment from the current branch. Override these with
`--org`/`--repo`/`--env` or `SKYR_ORG`/`SKYR_REPO`/`SKYR_ENV`. `deployments list`
and `deployments logs` default to all environments. Use `--env` or `SKYR_ENV`
to select one, including with `--follow`. For `deployments rollback`, `approve`
and `reject`, give the environment name as an argument. Set `SKYR_API_URL` to
select the instance. Use `--format json` for machine-readable output.

## The deployment lifecycle

A deployment moves through these states:

- **Proposed** — pushed for approval, not the environment's head, owning no
  resources. Compiled, tested and evaluated against live state on the ordinary
  cadence, but every effect it works out is recorded as a *plan* for a reviewer
  instead of being applied: nothing is created, updated, adopted or destroyed
  while a deployment is Proposed. One per environment. It leaves the state either
  by being approved — the same deployment becomes Desired — or by being discarded
  straight to Down, since it owns nothing to tear down. Listed as `PROPOSED`,
  held on somebody's decision. See the approval section below.
- **Desired** — actively reconciled: evaluate config, create/update/adopt
  resources. Most deployments start here.
- **Up** — the website's label for a converged Desired deployment; the API and
  the CLI keep reporting `DESIRED`. If every resource is non-volatile, Skyr also
  stops re-evaluating until the next push.
- **Lingering** — superseded by a newer push; waits while the new deployment
  rolls out and adopts shared resources. It keeps serving until the successor
  converges, and *not converged* includes a resource the successor cannot yet
  **declare** — one whose inputs are still pending — not just one it is still
  creating. Being unable to state a resource is not the same as no longer
  wanting it, so the predecessor keeps it alive rather than the successor
  converging around the gap. The deployment log names each such resource
  (`Waiting to declare <resource>: one of its inputs is still pending`, once per
  stuck declaration, and only on a pass with nothing else in flight — while
  resources are being created, a declaration waiting its turn is ordinary
  ordering). Where Skyr can tell which read has not resolved, the line ends by
  naming it (`… (waiting on <resource>)`) — the resource to go look at. Where it
  cannot, the line falls back to listing everything the declaration reads
  (`… (it reads <resource>, <resource>)`), which is a hedge rather than a
  verdict: the culprit is one of them. A resource whose *name* is itself
  derived from another resource's output holds the rollout the same way, and is
  named by type while it waits
  (`Waiting to declare a <type> resource: its own identity is still pending`).
  A **branch** the successor cannot decide holds the rollout the same way, and
  for the sharper version of the same reason: a resource declared inside an
  `if` whose condition is still pending is never even attempted, so there is no
  declaration to name. The log says where the program stopped short instead
  (`Waiting at <construct> in <module> (<span>): a pending value settled
  it, so a region that could declare resources went unexplored`), naming the
  reads it is stuck behind on the same terms as a declaration's line. One
  unreadable value is one line however many regions it kept the pass out of — a
  gate in a frontend, the `if` inside the helper that gate calls — because they
  resolve together. A branch that could not have declared anything is not a
  hold at all: picking between two strings leaves nothing undeclared, so a
  `?? pending` fence over a value you only interpolate is silent. Both rules
  cover every region a pending value skips rather than decides, not only a
  branch: an operator's right-hand side, an index expression, and the parts of
  an interpolated string after a pending one are held when they declare and
  silent when they do not.
  A declaration whose reads have settled is a dead end — nothing the
  deployment is doing can resolve it — and says so at warning severity
  whatever else is going on (`Stuck declaring <resource>: … and nothing in
  flight can resolve it`; `Stuck at <construct> in <module> …` for a branch),
  followed once by what the hold costs: while it
  lasts, resources removed from the program are kept rather than destroyed.
  Changing the program and pushing is the way out; the deployment keeps
  checking and repairing what it already owns in the meantime, and opens no
  incident. A stall is a **hold**, not a failure, and it is carried on the
  deployment as well as in the log — `skyr deployments list` counts holds in a
  `HELD` column and spells each one out beneath the table, and the API answers
  them on `Deployment.status.holds`. That is the surface to check when the log
  has scrolled past the moment the hold began. The same list carries the other
  waits that leave a healthy deployment unfinished: an unset, defaultless
  knob; a read of a resource another deployment has yet to create or update;
  and an unset knob in another deployment's environment, which waits on a
  person you may not be. Each names who is expected to clear it, and only the
  stalled declaration has nobody. The dead-end test asks the narrower set
  wherever Skyr has one: a declaration waiting on a read that is already final
  is stuck even while unrelated work is in flight. Where it cannot say which
  read it waits on, every resource the declaration reads has to have settled
  before the line is earned. **Do not expect the `Stuck declaring` line for
  every dead end**: a declaration deferred on a pending that reaches it with
  no resource behind it at all — a bare `Std/Plugin.pending` a frontend handed
  over without joining it to a read — keeps the ordinary `Waiting to declare`
  line, because Skyr cannot tell that apart from a value still on its way. A
  rollout that is not converging with only waiting lines in the log is that
  case; read the program rather than waiting for a warning.
- **Undesired** — teardown: resources not adopted by the successor are
  destroyed in dependency order. A **durable** resource holds this short of
  Down: its destroy waits for an authorized principal to approve it, and the
  deployment carries a hold saying so while everything else comes down around it.
- **Down** — nothing left; terminal.

**A commit's own tests run before anything is applied.** When the repository
declares any (the `scl` skill covers writing them), Skyr runs them once for the
commit — ahead of evaluating `Main.scl` at all, so a commit whose tests fail
creates, updates and destroys nothing. On a push that means the deployment it
would have replaced keeps serving untouched: the successor never adopts a
resource and never starts the predecessor's teardown, so the old one sits in
Lingering. On a fresh environment it means nothing is created. The blocked
deployment stays **Desired** and retries on the ordinary backoff, still
maintaining the resources it already owns — blocking withholds new work, never
maintenance — until a commit whose tests pass supersedes it. `skyr test` runs
the same cases locally and is what predicts the verdict; a repository with no
test code is unaffected.

Two things legitimately keep a deployment in **Desired forever** — that is
normal operation, not a stuck rollout:

- Any **volatile resource** (a `Container.Pod`, `Machine.Instance`,
  `DNS.Zone`, or an `HTTP.Resource` with a `check` represents external state that can drift, so
  Skyr keeps reconciling).
- A **branch or tag pin** in `Package.scle` dependencies: the deployment
  keeps following the foreign ref. Pin commit hashes to settle.

A deployment of only stable resources (keys, random values, artifacts,
images) settles into Up.

## Pushing for approval

A push to `deploy/<env>` proposes a deployment instead of deploying one: the
environment's head does not move, and the proposal is evaluated continuously —
same compile, same test gate, same reads of live resource state — recording what
it *would* do rather than doing it. Approving promotes that same deployment.

```sh
git push skyr HEAD:deploy/main            # propose
git fetch skyr                            # then, the change under review:
git diff skyr/main..skyr/deploy/main
git push skyr :deploy/main                # withdraw it
skyr deployments approve main             # or: reject main
```

- **Two verbs, and neither implies the other.**
  `environment:PushForApproval` on the environment gates any push to
  `deploy/<env>`, withdrawal included — deliberately *not* `environment:Delete`,
  since nothing real is deleted. `environment:ApproveDeployment` gates both
  approving and rejecting, and implies neither push nor delete authority.
  A first push through `deploy/…` into an environment that does not exist yet
  pairs its verb with `environment:Create`, as a first direct push does.
- **Protection is IAM, not a setting.** There is no protected-environment flag
  and nothing badges one. An org protects `prod-*` by granting
  `environment:Push` on `acme/shop::prod-*` to nobody (or one release role) while
  granting `PushForApproval` broadly, and `ApproveDeployment` to reviewers.
  Grants only add — there are no deny rules — so a wildcard `environment:Push` on
  `acme/shop::*` elsewhere undoes it, and the verb matcher `environment:Push*`
  grants *both* verbs. `Super` bypasses all policy and can always push directly;
  the expressible posture is narrow day-to-day roles plus `role:Assume` for the
  wide one. Self-approval is allowed — four eyes means not granting both verbs to
  one role. Note that `PushForApproval` is not read-only: a proposer's objects
  are unpacked into the repository's object store even if the proposal is never
  approved.
- **What discards a pending proposal**: any promotion of the head (a direct push,
  the API's deploy/commit mutations, a rollback, or the approval itself), a newer
  proposal, a rejection, a withdrawal, and deleting the environment — provided
  that deletion actually retires a deployment. Discarding goes straight to Down;
  a proposal owns nothing to tear down.
- **The review surface.** The proposal's resource graph is the plan: nodes are
  *certain* (what approving does) or merely *possible* (a region fenced behind a
  pending value), and each says which transition it would make — create, update,
  keep, or destroy — with an empty set meaning "not decided", never "nothing
  happens". The plan can be clipped for size or have parts withheld for
  permission, and either voids any conclusion drawn from what is **absent**:
  while one is true, a resource missing from the plan is not one the proposal
  would leave alone. An empty plan means the pass never got as far as evaluating
  (compile error or failed tests), or has not reported yet, or the configuration
  declares nothing and there is nothing live for approving to strand — never
  "this does nothing".
- **The plan also says what approving would delete.** A promoted deployment
  adopts what it declares and nothing else, and whatever the deployment it
  replaces still owns is torn down behind it — so the plan draws every resource
  the environment holds now that the proposed configuration names nowhere, as
  the resource it is with a **destroy** on it. That is deletion by *absence*, and
  which kind of node carries the destroy is what tells the two apart: on a
  declaration it is one the configuration asked for, on an existing resource it
  is the opposite — nothing asks for it, and the deletion is the whole of what
  the plan's silence about it amounts to. The review counts them apart from
  declared destroys and hedges the unsure ones ("to delete", "may be deleted"),
  and draws them in the graph with their dependency edges, so a doomed subtree
  hanging off a resource that stays reads as one.
- **A deletion is certain only where the plan can be believed silent.** No
  declaration names the resource, so the reading is decided by the plan — and,
  in one case, by the resource's own type: nothing clipped for size, no region
  left unexplored, and every declaration whose name is still unsettled ruled out
  by its type. Clipping or an unexplored region hedges *every* deletion; an
  unsettled name hedges only the resources whose type it could still turn out to
  name, so certain and hedged deletions sit side by side in one plan. A
  configuration declaring **nothing at all** is the extreme: it reads as the
  whole environment marked for deletion, the most destructive approval there is
  — but only where the last report succeeded and is at least as recent as the
  plan, which is what keeps the equally empty plan a failed pass leaves behind
  from ever reading that way. A vouching report can lag by a pass, and in that
  window the same configuration shows as "No declarations" with no teardown on
  it; the next pass settles the vouching. And a plan that could not be read at
  all arrives empty *and* clipped, which is neither of those: it strands
  nothing, and is reported as clipped rather than as declaring anything.
- **What the deletions leave out.** **Sticky** resources are never among them:
  they are marked to outlive whoever declared them (`Artifact.File` is one), so
  being left unnamed is no fate for them. A **durable** resource *is* named, but
  approving the deployment does not destroy it: the destroy that follows is held
  for an approval of its own (see "Durable resources: deletion waits for
  approval"). And the set is a floor on both surfaces, the counts and the graph
  alike — it is filtered by your `resource:View` one resource at a time, and one
  you may not see is dropped
  with **no flag saying so**, since that it exists at all is exactly what a
  denial withholds. The review's warning that part of the plan names resources
  you may not see is about what the plan *names*; its absence promises nothing
  about the deletions being complete.
- **The verdict does not block the decision.** A proposal that fails its tests or
  does not compile opens the usual `TestFailure`/`BadConfiguration` incident and
  can still be approved; approving clears none of it. That is safe because
  approval skips nothing — the promoted deployment runs the same gate again, and
  a commit whose tests fail materializes nothing while the predecessor keeps
  serving. Read the verdict anyway: approving a failing proposal buys a held
  rollout.
- **Decisions bind to one exact deployment.** The CLI resolves the environment's
  pending deployment, prints the commit, what deciding does, the holds and any
  open incident, then makes you type the environment's QID (`--yes` states it up
  front, and is required with no terminal). A newer proposal landing in between
  makes the decision refuse, saying what became of the one you decided about and
  to go and read the pending one. **Both** decisions are
  gated, unlike a rollback's restoring outcome, because the operand is somebody
  else's commit and is never in argv.
- **An environment can be born proposed** — a first push to `deploy/newenv`
  gives it a `deploy/newenv` ref, no head, and nothing running. It exists (it is
  listed, it has a page) but has no current deployment. Clearing it takes a
  withdrawal, a rejection, or an API teardown: there is no `newenv` ref for
  `git push skyr :newenv` to delete, and a deletion that retires no deployment
  discards no review, so `environment:Delete` alone cannot clear it over Git.
- **Nobody is notified.** A waiting review is found by looking — the
  environment's page, or `skyr deployments list`, where a proposal is an ordinary
  row in state `PROPOSED` with its hold (its `RESTORES` cell is blank: rollback
  lineage is recorded at promotion, and a proposal cannot be rolled back).

## Durable resources: deletion waits for approval

A **durable** resource is protected against unapproved deletion. Durability is a
per-resource marker, answered on every transition like volatility and stickiness.
The web shows this marker. `skyr resources list` shows the approval state instead:
a `DELETION` column reading `PENDING` or `APPROVED`, empty for a resource holding
none (`--format json` carries a `deletion_approval` object).

- **`deletionProtection: Bool?`** controls this marker on `Skyr/Storage.Disk`,
  `Skyr/Net.Gateway`, all five `Skyr/Knob` types, `Skyr/PKI` private keys
  (`ED25519PrivateKey`, `ECDSAPrivateKey`, `RSAPrivateKey`), and
  `Skyr/IAM.ServiceAccount`. It defaults to `true` for writable (`.readWriteOnce`)
  Disks, blank or image-seeded, including existing writable Disks at their next
  transition; it defaults to `false` for read-only image Disks and the other
  types. A Disk or a gateway's public IPv4 address stays reserved while its
  deletion is held. Where VDC pricing is active, charges continue until
  approval lets deletion proceed.
- **To lift protection**, apply an update with `deletionProtection: false`
  before removing the declaration in a separate push. This does not replace the
  resource or change its contents. Or remove the declaration and approve the
  held deletion. Once env, repo or org teardown is underway, it waits for
  approval of every held deletion, with no timeout or force option.
- **`Skyr/HTTP.Resource`** marks itself durable in the window before it has
  stored the request that deletes its remote side; it does not take this flag.

- **What a held destroy looks like.** The first `Destroy` — from a teardown, from
  dropping the declaration, or from `skyr resources delete` — is recorded as a
  *request* and stops there. Nothing is destroyed, the resource's log says
  `Awaiting approval to destroy`, and everybody whose role may approve it is
  notified. Where the destroy came from a deployment — a teardown, or a program
  that dropped the declaration — that deployment keeps re-asking every pass and
  carries a **hold**: `skyr deployments list` counts it in `HELD` and spells it
  out ("Waiting for the deletion of `<resource>` to be approved …"), and the
  deployment page shows it under Health. That hold is why an Undesired
  deployment sits without reaching Down; it is not a failure and opens no
  incident. A `skyr resources delete` of a resource its deployment still
  declares is one request rather than a standing one — nothing re-asks for it
  and no hold is reported — but the request stands until an authorized principal
  approves it or the resource is reconciled again.
- **How to approve it.**

  ```sh
  skyr resources approve-deletion stockholm:Skyr/HTTP.Resource:subscription
  skyr resources approve-deletion Skyr/HTTP.Resource:subscription --yes
  ```

  It prints what is held (resource, environment, when it was first held, the
  declaring deployment) and makes you type the resource's **full QID** back;
  `--yes` states that up front and is **required** with no terminal. It refuses,
  sending nothing, when the resource is not there, when nothing is awaiting
  approval, and when the deletion was already approved — naming that first
  approver and when. The web has the same decision on the resource page and on
  the resource list; the API is `approveResourceDeletion(resource: <QID>)`.
  A user whose own account is pending deletion cannot browse resource metadata.
  Instead, use the personal organization's **Deletion status** page, or run
  `skyr resources held-deletions` and pass a listed full QID to
  `skyr resources approve-deletion`. The CLI confirms the QID without reading
  the resource, and the mutation checks that its deletion is still pending.
- **Approving and deleting are separate permissions.** Approving needs
  `resource:ApproveDeletion` on the resource. Any principal with this permission
  can approve, including a deployment role or the principal that requested the
  deletion. Approval lifts the hold and destroys nothing, and it implies no
  `resource:Delete`. So `skyr resources delete` on a durable resource has to be
  **run again after approval** — the first run only requested it, the second
  one carries it out under the delete permission. (The
  web does that second call for you when the approver holds both; the CLI does
  not.) An approval is recorded once and never re-stamped — a second approver is
  told who decided it and when — and it outlives what it released: the tombstone
  says who approved the deletion and when.
- **Withdrawing is declaring it again.** Any non-destroy transition — create,
  update, adopt, check — clears the request, approved or not, so pushing a
  configuration that still declares the resource is how to keep it. A deployment
  merely continuing to run withdraws nothing: an unchanged, non-volatile
  resource is given no transition at all, so it takes a push or a changed
  declaration. A later destroy needs a fresh approval; the cleared one is not
  redeemable.
- **It still works during a repo or org deletion.** `resource:ApproveDeletion`
  is in the delete family, so the freeze a `deleting` entity is under lets it
  through — otherwise the cascade would wait forever on a decision nobody was
  allowed to make. It is never grantable to `Anonymous`.

## Rolling back

Every deployment Skyr promotes records its **rollback target**: the deployment
that was current immediately before it. A rollback redeploys that target's
commit as a **fresh deployment** — no old deployment is revived — through the
same compile → test → evaluate → converge path as any push.

```sh
skyr deployments rollback main
skyr deployments rollback main --reason "checkout error rate spiked after 3f2a1c"
skyr deployments rollback main --reason-file ./why.txt   # `-` reads stdin
```

- **It is ordinary safe supersession.** The deployment being rolled back goes
  Lingering and **keeps serving** until the rollback deployment bootstraps. If
  the restored commit no longer compiles or its tests now fail, nothing is torn
  down and the serving deployment carries on. Pushing again recovers.
- **Rollbacks compose.** A rollback result takes its *commit* from the target but
  inherits the target's *own* target, so repeated rollbacks walk back one
  deployment at a time. Deployed `A -> B -> C`: rolling back `C` gives `B'`
  (whose target is `A`), rolling back `B'` gives `A'` (no target).
- **A deployment with no target tears the environment down — the one dangerous
  outcome here.** It does not fail and does not no-op: it destroys every resource
  in the environment, exactly as `git push skyr --delete` would. Three kinds of
  deployment have no target: an
  environment's first one, a rollback result that restored such a first one, and
  **any deployment created before the instance recorded rollback lineage** (it is
  never backfilled, so one ordinary push is what gives such an environment a
  target again). Check before acting: `skyr deployments list` prints
  `none (teardown)` in `RESTORES` for an inert deployment. The CLI prints the
  consequence and then makes you type the environment's QID for that outcome
  (`--yes` states the intent up front, and is **required** with no terminal to
  prompt on — a piped stdin, or one already spent on `--reason-file -`). The
  restoring outcome is deliberately ungated. The git ref survives a teardown, so
  pushing re-creates the environment.
- **The request binds to one deployment.** The command takes an environment but
  resolves its current deployment and submits that exact one, so a push landing
  in between makes the rollback **refuse** and name what is current now. Retries
  are safe: the plan is recorded durably before anything happens, so a repeat, a
  crash, or a racing request all resolve to that same rollback.
- **Reasons** are kept verbatim as permanent provenance, newlines included: at
  least one non-whitespace character, at most 512 characters. `--reason` and
  `--reason-file` conflict. Omitted, the recorded default names the asker —
  `Manual rollback` for a person, `Rollback condition reached` for
  `Rollout.Rollback`.
- **Permission** is `environment:Rollback` on the environment, covering both
  outcomes, teardown included. It implies neither push nor delete authority and
  is never anonymous. A rollback from config runs on the *deployment role*, which
  must be granted the verb explicitly.
- **History** answers all of it and `skyr deployments list` prints it: `RESTORES`
  (target, or `none (teardown)`), `ROLLED BACK` (`-> <id>` or `torn down`),
  `ROLLBACK OF` (this row is itself a rollback result), plus each reason verbatim
  beneath the table. Two reading rules: `RESTORES` is **lineage, not an offer** —
  it is filled in for Lingering and Down rows too, and only the *current*
  deployment can actually be rolled back; and a successor id is reserved before
  its row exists, so a reference to it can briefly resolve to nothing and is
  expected to appear on the next poll.

**From the config itself.** `Rollout.Rollback` is the same operation as a
resource, so a deployment can roll *itself* back:

```scl
import Skyr/Rollout

// Whatever your code decides from — a knob, a version, or a pod's own
// `health` output (`.degraded`/`.failing` once that pod has worked at least
// once; pending before then, so a condition over it simply waits).
if (degraded)
    Rollout.Rollback({ reason: "Health check remained degraded" })
else
    nil
```

Declaring it **is** the request; there is nothing to read off it, and whether to
roll back is ordinary control flow rather than an input. The record is required
even when empty — `Rollout.Rollback({})`; `Rollout.Rollback()` does not compile,
since SCL has no omittable arguments. Identity is *this deployment plus the
reason* and nothing else, so: the same reason twice in one deployment is one
request; two different reasons are two requests that the platform serializes to
one recorded rollback; a reconcile retry asks for the same one; and the same
reason in a *later* deployment is a new request — a condition still true after
the rollback rolls back again, one step further. Every attempted reason lands in
the deployment log even when it loses the race or is refused. The deployment role
needs `environment:Rollback`, granted in the repository's own `IAM.Policy`.

**This is the surface with no interlock**, unlike the CLI and the web dialog: it
asks nobody and runs on a reconciliation pass, so if the declaring deployment has
no rollback target the declaration tears the environment down unattended. Check
the environment's `RESTORES` before wiring one up, and note that each rollback
leaves a deployment whose own target is one step further back — a condition still
true afterwards walks the lineage down to the inert one.

## From a pod to a public domain

The complete path from "a container runs" to "https://example.com serves
it". Each stage is deployable on its own; later stages extend the same file.

### Run a container

```scl
import Skyr/Container
import Std/Path

let image = Container.Image({
    name: "web",
    context: ./app,
    containerfile: Path.read(./app/Containerfile),
})

let pod = Container.Pod({
    name: "web",
    scratch: 1073741824,   // bytes for image layers and writable roots; required
    containers: #{ "web": {
        image: image.url,
        cpu: 500,          // millicores; hard limit and reservation
        memory: 268435456, // bytes (256 MiB); hard limit and reservation
    } },
})
```

`Image` builds from a directory in the repo and pushes to this instance's
registry as `cr.<apex>/<org>/<repo>/<name>` (lowercased; one repository shared
by every environment of the repo, each build also moving the environment's tag,
e.g. `:main`); `image.url` is the digest-pinned reference and `image.digest` the
manifest digest. A Pod pulls such an image through the platform's own link, so
it needs no NIC or gateway — which is why the pod above has neither. Public
images (`"docker.io/library/caddy:2"`) work as `image` values only given a
gateway and data NIC (below). `containers` is a **name-keyed map**
(`#{ "name": { ... } }`); the key names the container in logs and, for
containers that can finish, in the pod's `exitCodes` output. `cpu` and
`memory` are **required** on every container — both are hard limits. Containers
in the same pod share a network namespace, so siblings reach each other on
`localhost`.

**Health probes.** A service without a probe counts as ready when its process
starts. On a container with `restart: .always` (the default), add
`probe: { kind: .http({ port: 8080, path: "/health" }) }` for a GET that passes
on HTTP 200–399 (`path` defaults to `/`), or
`probe: { kind: .tcp({ port: 8080 }) }` to check that a TCP connection opens.
Both dial `127.0.0.1` inside the pod: a listener bound only to IPv6 or the pod's
data address cannot answer, and a sibling listening on the port can satisfy
the check. No port needs to be published.

Optional probe fields and defaults: `initialDelay` (none), `interval` (5 s),
`timeout` (1 s), `failureThreshold` (3), `startupWindow` (120 s). Write
positive durations using `Std/Time`, e.g. `Time.second`. The container starts
unready and becomes ready on the first pass. Before that, a failure stops it
only once the startup window has elapsed. After the first pass, reaching the
failure threshold clears readiness and stops the container. It restarts with
the usual backoff and starts probing anew. The pod reads Degraded while a
probe is unready; probe failure opens no incident.

Use `with (pod.health)` around a dependent declaration to wait for the pod's
first Healthy result, which requires every probe to pass. Using just the pod's
address does not wait for health. In a `Rollout.ReplicaSet`, return the whole
pod to gate the roll on readiness. This is a first-start gate, not a continuous
one: dependents still need to retry when the service restarts. Adding, changing
or removing a probe replaces the pod, and replacing a pod that holds a
`Storage.Disk` has downtime even with a readiness gate.

**What a pod costs.** A Pod runs as its own hidden virtual machine, sized from
its claims: CPU is the sum of the containers' `cpu` plus a fixed 250 m guest
allowance (the containers may sum to at most 31750 m), memory is the sum of
their `memory` plus a guest allowance (for the current guest 544 MiB plus an
eighth of the containers' total, rounded up to whole MiB). The allowances are
fixed, not configurable, and part of what the pod reserves. Where VDC pricing
is active, a Pod is charged for its Machine's CPU, memory and scratch
reservations, including the guest allowance. Disks and a gateway's public IPv4
address are priced separately. Gateway egress is billed to the gateway's owner,
not per Pod, where egress metering and pricing are enabled (development only).
The pod's usage charts show actual utilization, not billed reservations.
A pod keeps the guest version (and allowance)
it was created with: there are **no forced guest upgrades** — a pod picks up a
newer guest only when it rolls over to a new identity. The machine itself is
invisible: no power actions, no console, nothing to address but the pod.

**Running something other than the image's default.** A container starts its
image's own `ENTRYPOINT`/`CMD` unless it says otherwise. The optional
`execute` field replaces exactly one of those two halves — `.arguments([…])`
keeps the entrypoint and replaces the `CMD` (the flag-passing case, which needs
an image that *has* an `ENTRYPOINT`: on a `CMD`-only image the first argument is
exec'd as the program and the container dies), `.command([…])` replaces the
entrypoint and drops the `CMD` (the whole command line — one image serving both
a service and a migration, and the right choice for a `CMD`-only image). Nothing parses a
shell, so a pipeline is `.command(["/bin/sh", "-c", "a | b"])`, and an empty
argv is rejected. An argv takes no `.secret(…)` and is stored, logged and
hashed verbatim — pass credentials through `env`. `workingDirectory: Str?`
replaces the image's `WORKDIR` and must be an **absolute** path. Both are part of the pod's identity, so changing
either recreates the pod.

```scl
containers: #{ "migrate": {
    image: image.url,        // the same image the service runs
    cpu: 500,
    memory: 268435456,
    execute: .command(["/app/bin/migrate", "--yes"]),
    workingDirectory: "/app",
    restart: .onFailure,
} }
```

**Narrowing the build context.** Everything under `context` goes to the
builder, so a `COPY . .` bakes in whatever is lying around — `node_modules`, a
stray `.env`, a local build directory. The optional `ignorefile` input excludes
paths, and like `containerfile` it takes the file's *content*, not a path to
it: `ignorefile: Path.read(./app/.containerignore)`, or the patterns written
inline. The syntax is Docker's and podman's, not gitignore's — one pattern per
line, `#` comments, anchored at the context root (`node_modules` excludes the
top-level entry only, `**/node_modules` excludes it at any depth), `*` and `?`
never crossing a `/`, and a leading `!` negating with the *last* matching
pattern deciding (`*` followed by `!dist` ships `dist/` and nothing else).
There is no filename convention: a `.containerignore` sitting in the context is
an ordinary file until something passes it as this input, so the patterns may
live anywhere or come from any file. Excluded files never reach the builder at
all, and a line that isn't a valid pattern fails the build naming it.

### Public images and scratch

A public OCI image, such as `docker.io/library/busybox:1.37` or
`docker.io/library/busybox@sha256:<64 hexadecimal digits>`, requires both Pod
`gateway:` and a data NIC attached to one of that gateway's networks (next
section). Prefer digest pins for reproducibility.

The guest pulls anonymously over HTTPS through the Pod's data NIC and the
user's VDC gateway. There is no platform pull-through/cache or support for
private third-party registry credentials.
Only the instance's exact `cr.<apex>` host uses the platform service-link mirror;
its images must be digest-pinned and work even on NIC-less Pods with no gateway.
Lookalike hosts and public references cannot use that mirror as a proxy.
Pulling from `cr.<apex>` needs `oci:Pull` on the normalized repository
(`acme/shop/web`), which the default `Super` deployment role has.

The same split governs **image builds**. Every build starts cold on a hidden
builder pod (no build cache). Without `network`, the builder reaches only this
instance's registry: every `FROM` must be a digest-pinned `cr.<apex>` image, and
a public `FROM` fails inside BuildKit with a network error. Give the build a
network and a gateway serving it (declared as in the next section) to pull
public bases and let `RUN` steps reach the internet:

```scl
let image = Container.Image({
    name: "web",
    context: ./app,
    containerfile: Path.read(./app/Containerfile),   // FROM docker.io/library/node:22
    network: lan,
    gateway: gw,
})
```

`name`, `context`, `containerfile`, `ignorefile`, `network` and `gateway` are
the build's identity; `cpu`/`memory`/`scratch`/`timeout` only size it
(defaults 1000 m, 1 GiB, 8 GiB, 45 minutes; at most 2 hours). Publishing needs
`oci:Push` on the repository and `oci:Tag` on `<repository>:<env tag>`, and
builder egress the same `resource:AttachPodToNetwork` /
`resource:RoutePodThroughGateway` grants a pod needs. Build traffic is billed
like any other gateway egress where metering and pricing are enabled. Pulls
are anonymous; private third-party registries are not supported.

Build contexts are limited to 512 MiB of extracted content and 100,000 visited
entries, with at most 64 MiB per file or symlink target. Use `ignorefile` to
narrow the context and split oversized files. Git tree and commit objects are
also bounded to 8 MiB and 1 MiB. Total tree metadata is capped at 32 MiB and
directory depth at 128. Excess concurrent builds receive a retryable
capacity refusal before extraction; the deployment retries automatically.

Required `Pod.scratch` is bytes for unpacked layers, writable container uppers
and scratch-backed volumes. Skyr does no sizing or auto-growth. Image-preparation
`ENOSPC` is a terminal startup failure, not a silent retry loop; the Pod agent log
names a lower bound for the required capacity and an incident opens. A Pod that
has never been ready keeps `health` pending, not `.failing`. Increase `scratch`
and roll the Pod to recover. Scratch is host-local: it survives a reboot on the
same host and is blank after the pod moves (images are pulled again), so it is
never durable storage.

### Networks, gateways and ports — how ingress works

A Pod has no network of its own beyond the platform service link (DNS, this
instance's registry, exec and port-forward). Networking is `Skyr/Net`: Pods
attach NICs to a private `Net.Network`, route their internet traffic through a
`Net.Gateway` on one of those networks, and accept internet traffic only
through the gateway's declared ports:

```scl
import Skyr/Net
import Std/Option

let lan = Net.Network({ name: "lan", ipv4: "10.42.0.0/24" })
let gw = Net.Gateway({ name: "gw", networks: #{ "lan": lan } })

let pod = Container.Pod({
    name: "web",
    scratch: 1073741824,
    containers: #{ "web": { image: image.url, cpu: 500, memory: 268435456 } },
    nics: #{ "lan": { network: lan } },
    gateway: gw,
})

let https = gw.Port({
    protocol: .tcp,
    port: 443,
    target: Option.unwrap(pod.nics["lan"]?.ipv4),
    targetPort: 8443,
})
```

- `nics` is keyed by a name of your choosing (1–32 letters, digits, `-`, `_`
  or `.`); `pod.nics["lan"]` carries the allocated `ipv4`/`ipv6`/`mac` and reads
  as pending until allocated, so the port above defers. Up to 12 NICs, on
  non-overlapping networks in the Pod's region. All containers share the Pod's
  network namespace; there is **no Pod firewall**.
- `gateway:` gives the Pod default routes through the gateway on its NIC on one
  of the gateway's networks (the lowest matching key). Without it there is no
  internet egress.
- `gw.Port` forwards one public port of the gateway's public address of the
  target's family to an address on one of its networks; one port per (family,
  protocol, port). The default `addressTranslation: .destinationOnly` keeps the
  client's address, so the target must route replies back through the gateway
  (`gateway:` above); `.full` also rewrites the source, for a target that is
  not routed through it.
- The listener must bind the Pod's data address or a wildcard address of the
  port's family (`0.0.0.0` for IPv4, `[::]` for IPv6); there is no address
  translation between families.
- **Any NIC or gateway change rolls the Pod over**: the replacement gets new
  MACs and addresses, and resources built from `pod.nics` (ports, DNS records)
  re-point automatically.
- Permissions: `resource:AttachPodToNetwork` on each network,
  `resource:RoutePodThroughGateway` and `resource:PublishGatewayPort` on the
  gateway, `resource:AttachGatewayToNetwork` on each network the gateway joins.

The gateway's public addresses (`gw.publicIpv4`, an Elastic IP, and
`gw.publicIpv6` when a network has IPv6) **stick until the gateway is
deleted**, across Pod replacement and redeploys — they are the stable entry
point to put in DNS. Set `deletionProtection: true` on `Net.Gateway` to hold its
removal for approval and retain those addresses while held; the default is
`false`. Full reference: the `Skyr/Net` and `Skyr/Container` pages of the SCL
reference.

**Gateway egress.** Where metering and pricing are enabled (development only),
the gateway owner's organization pays €0.12 per GiB of IPv4 and IPv6 bytes,
including IP headers, that leave through the gateway's public interface toward
public destinations. This includes Skyr's own public endpoints if reached via
the uplink, even if traffic stays on AWS's network. Ingress is free; outbound
replies count. Private networking, internal service links and unrelated host
traffic do not count.

### A custom domain

`Skyr/DNS` serves authoritative DNS for user-owned domains:

```scl
import Skyr/DNS

let zone = DNS.Zone({ domain: "example.com" })

zone.ARecord({ name: "@", addresses: [Option.unwrap(gw.publicIpv4)] })
zone.CNAMERecord({ name: "www", target: "example.com" })
```

- The zone's `nameservers` output lists four hostnames under the instance
  apex. Delegating the domain to them at the registrar is what makes Skyr
  authoritative — the delegation itself is the proof of ownership. The
  volatile `status` output reports what public resolvers see as an enum
  atom: `.delegated`, `.partial`, `.wrong`, or `.pending`.
- Record names are relative to the apex: `"@"` for the apex, `"*"` for a
  wildcard. Available types: `ARecord`, `AAAARecord`, `CNAMERecord` (not at
  the apex), `ALIASRecord` (apex-safe server-side alias), `TXTRecord`,
  `MXRecord`, `SRVRecord`, `NSRecord` (sub-delegation), `CAARecord`.
- Bad inputs raise `DNS.InvalidDnsInput` at evaluation time: a name outside the
  grammar, a CNAME or NS at the apex, a CAA `flags` outside 0–255, and a
  `ttl`/`defaultTtl` that is not a whole number of seconds from 1 to 2147483647
  — which rules out anything sub-second or fractional, and anything past
  roughly 68 years. Use a multiple of `Time.second`, `Time.minute`, `Time.hour`
  or `Time.day`. The raise fails at the offending call rather than at the
  plugin. `skyr check` does not evaluate, so it does not report these errors.
  A calendar-month span (`Time.month`, `Time.year`) is refused
  earlier still: a TTL is a `Time.Duration`, a fixed length, and a calendar span
  is a `Time.CalendarDuration` — a type error, which `skyr check` does report.
  Records default to the zone's `defaultTtl`, itself 5 minutes unless set.
- Two rules between records of one zone fail the deploy instead: a CNAME
  shares its name with no other record, and only A/AAAA glue for the delegated
  nameservers may sit below an `NSRecord` sub-delegation. For example, `NS dev`
  pointing at `ns1.dev.<domain>` allows `A ns1.dev` but not `A api.dev`,
  regardless of deployment order.
- Point public records at the gateway's public addresses, never at a Pod's
  private NIC addresses: those change whenever the Pod rolls over.

### TLS

Skyr forwards TCP to the pod; it does not terminate TLS — certificates live in
your containers. For public HTTPS the practical pattern is a
[Caddy](https://caddyserver.com) sidecar: it obtains and renews ACME
certificates automatically and reverse-proxies the app over `localhost`:

```scl
let caddyfile = Container.ephemeralVolume({
    files: #{ "Caddyfile": .literal("example.com\n\nreverse_proxy localhost:8080\n") },
})

let pod = Container.Pod({
    name: "web",
    scratch: 2147483648,
    nics: #{ "lan": { network: lan } },
    gateway: gw,
    containers: #{
        "app": { image: image.url, cpu: 500, memory: 268435456 },
        "caddy": {
            image: "docker.io/library/caddy:2",
            cpu: 250,
            memory: 134217728,
            mounts: #{ "/etc/caddy": { source: .volume(caddyfile), readOnly: true } },
        },
    },
})

let podIp = Option.unwrap(pod.nics["lan"]?.ipv4)
gw.Port({ protocol: .tcp, port: 80, target: podIp, targetPort: 80 })   // ACME HTTP-01 + redirect
gw.Port({ protocol: .tcp, port: 443, target: podIp, targetPort: 443 })
```

(The domain must already resolve to the gateway for ACME to succeed.) The zone's
`CAARecord` can restrict which CAs may issue for the domain.

Alternatively, obtain the certificate itself declaratively with
`Skyr/PKI/ACME` and mount the PEM into whatever terminates TLS — no in-container
ACME client. DNS-01 composes with `Skyr/DNS` and is the only method that issues
wildcards:

```scl
import Skyr/PKI
import Skyr/PKI/ACME

let key = PKI.ECDSAPrivateKey({ name: "web-tls" })

let account = ACME.Account({
    name: "prod",
    directoryUrl: "https://acme-v02.api.letsencrypt.org/directory",
    contacts: ["mailto:ops@example.com"],
    agreeToTermsOfService: true,
})

let cert = account.DNS01Certificate({
    privateKey: key.pem,   // the sealed key's Secret.Ref, never a PEM
    domains: ["example.com", "*.example.com"],
    zone: zone,   // the DNS.Zone above — it satisfies the ChallengeZone façade
})
// cert.certificate is pending until issued (status `.issued`), so anything
// mounting cert.certificate.pem is ordered after issuance. Skyr publishes the
// challenge records, drives validation, and renews automatically with no gap.
```

`directoryUrl` must be an `https` CA on the public internet: a deployed
account refuses a loopback, private, link-local, or otherwise non-public
directory.
The same restriction applies to the hosts the challenge self-check reaches, so
an HTTP-01 domain and a DNS-01 zone's nameservers have to resolve publicly —
but there it shows up as a certificate that waits in its challenge state
rather than one that fails, since an unreachable host is indistinguishable
from a challenge that is not in place yet.

Certificates/chains are public PEM outputs; the private key stays sealed in
the secrets vault — deliver it by seeding an ephemeral volume with
`.secret(key.pem)` and mounting that volume into whatever terminates TLS:

```scl
let tls = Container.ephemeralVolume({
    files: #{
        "tls.crt": .literal("{cert.certificate.pem}{cert.certificate.chainPem}"),
        "tls.key": .secret(key.pem),
    },
})

// …inside the terminating container: reads /run/tls/tls.{crt,key}
mounts: #{ "/run/tls": { source: .volume(tls), readOnly: true, userId: 1000 } }
```

A volume carrying any `.secret` is mounted owner-only (`0700` root dir, `0600`
files — an explicit `permissions` on the mount overrides the mode) owned by
the mount's `userId`/`groupId`, defaulting to root — so name the uid the
image's `USER` runs as, or the process cannot read its own key.
Grants are explicit: the deployment role needs `resource:Update` on the key and
the ACME account (sealing their material) and `secret:View` on their secrets
(`<resource QID>!pem`, `!credentials`) to sign with them — an `IAM.Policy` with
wildcard objects like `"<org>/<repo>::*"` covers both; the default `Super`
deployment role already does.

For private or internal chains, `Skyr/PKI` generates keys and signs CSRs
in-config.

### Private networking

Pods reach each other privately over a `Net.Network`, the same networks
`Skyr/Machine` instances use:

```scl
let api = Container.Pod({
    name: "api",
    scratch: 1073741824,
    containers: #{ "api": { image: image.url, cpu: 500, memory: 268435456 } },
    nics: #{ "lan": { network: lan } },
})

// Private DNS: resolvable as api.lan.internal by everything on lan.
lan.dns.A({ name: "api", addresses: [Option.unwrap(api.nics["lan"]?.ipv4)] })
```

- Ranges: `ipv4` RFC 1918 /16–/29, `ipv6` ULA /48–/120, either or both. A
  network's ranges are part of its identity; changing one makes a new network.
- Separate networks never reach each other, even with overlapping ranges, and
  there is **no router or peering resource**. A workload that must talk on two
  networks attaches a NIC to each (their ranges must not overlap).
- `net.dns.A`/`net.dns.AAAA` names resolve as `<name>.<network name>.internal`,
  only for workloads with a NIC on that network, through the service-link
  resolver every Pod has. Publishing needs `resource:AttachDnsRecordToNetwork`
  on the network, separate from attaching.
- Traffic on a private network is not charted as Pod internet traffic and
  carries no Container-specific meter.

## Sharing networks, gateways, and Disks across repos

Networks, gateways and `Storage.Disk`s are shareable across repositories: the
owner exports the handle its constructor returned, the consumer imports it via
a `Package.scle` dependency (the `scl` skill covers imports). The identity
strings on those handles are full resource QIDs; a hand-assembled handle that is
not one of the right type is refused where it is used.

Using a shared resource needs the read chain (`repository:View` +
`environment:View` + `resource:View`) **plus** the use verb, whose object is
the used resource's full QID. One policy in the *owner's* config covers it:

```scl
IAM.Policy({
    name: "app-uses-platform",
    subjects: ["acme/app::*:Skyr/IAM.Role:app-deployer"],
    verbs: ["repository:View", "environment:View", "resource:View",
            "resource:AttachPodToNetwork", "resource:AttachPodToDisk"],
    objects: ["acme/platform", "acme/platform::main",
              "acme/platform::*:Skyr/Net.Network:*",
              "acme/platform::*:Skyr/Storage.Disk:uploads-*"],
})
```

A `Network` or `Disk` QID ends in its declared `name` plus a content hash, so
match it with `<name>-*`. The use verbs are `resource:AttachPodToNetwork`,
`resource:AttachMachineToNetwork`, `resource:AttachDnsRecordToNetwork`,
`resource:AttachGatewayToNetwork` (checked against the network),
`resource:RoutePodThroughGateway`, `resource:RouteMachineThroughGateway`,
`resource:PublishGatewayPort` (checked against the gateway),
`resource:AttachPodToDisk` and `resource:AttachMachineToDisk` (checked against
the Disk). (Two more verbs sit outside the standard family without being use
verbs at all: `resource:ForwardPodPort` and `resource:ExecInPod` are checked
when an *operator* reaches into a running pod, not at any transition — see
"Watching a rollout".) Enforcement is **uniform** — your own environment's
resources are checked too; it's invisible only because a repo's deployment role
defaults to the org's `Super` role, which short-circuits within that org. A
restricted role needs the grants for its own resources as well. A refusal names
the verb and the object QID, plus the acting role when the deployment presented
one.

Revocation is **lazy**: it bites on the holder's next transition, never
detaching a running pod. There is no owner-initiated eviction, so a resource
you share can be held by its current user until they release it; the owner's
only forced remedy is deleting the resource (for a network, that takes every
attachment and record on it). Dropping an attachment, route, port or mount
always succeeds, even after the grant is gone.

## Restart, jobs, and scheduled runs

There is **no Job or CronJob resource** — run-to-completion and scheduling are
per-container policy on an ordinary `Container.Pod`. Each container takes four
optional policy fields:

- **`restart`** — `.always` (default: restart on any exit — crash recovery for
  services and sidecars), `.onFailure` (restart only on a non-zero exit; a zero
  exit is final — retry-until-success), or `.never` (any exit is final).
  Restarts run in place with automatic exponential backoff (500 ms, doubling
  to a 30 s cap). The default means every pod gets crash recovery for free.
- **`keepAlive`** — `Bool`, default `true`. The pod **finishes** once every
  keep-alive container has terminated: its machine stops, but **keeps its CPU,
  memory and scratch reservation until the Pod resource is destroyed** (stopped
  is not deleted). At least one container must keep the pod alive (else
  rejected at eval). A `keepAlive: false` sidecar is stopped when the pod
  finishes.
- **`maxRetries`** — `Int?`, valid only with `.onFailure`; absent means retry
  forever, `N` permits `N + 1` executions before the last failing exit is final.
- **`timeout`** — `Time.Duration?`, an optional per-attempt kill budget.
  When set, it must be positive; absent means no timeout. There is no policy
  ceiling: the technical maximum is 9,223,372,036,854,775,807 milliseconds
  (a signed 64-bit integer). A `Time.Duration` is a fixed length (a multiple of
  `Time.second`, `Time.day`, `Time.week`, and so on); a calendar-month span is a
  `Time.CalendarDuration` and does not type-check here.

A `probe` is for services with `restart: .always`, not job containers using
`.onFailure` or `.never`. Bound a stuck job attempt with `timeout`.

A **job** is just a pod whose container uses `.onFailure`/`.never`; job-ness is
implied by configuration, never declared.

```scl
import Skyr/Container
import Std/Time

// The migration runs until it exits 0 or exhausts its five retries. The pod's
// machine then stops but keeps its reservation until the Pod is destroyed.
let migrate = Container.Pod({
    name: "migrate",
    scratch: 1073741824,
    containers: #{ "migrate": {
        image: migrateImage.url,
        cpu: 500,
        memory: 268435456,
        restart: .onFailure,
        maxRetries: 5,
        timeout: Time.multiply(Time.minute, 10),
    } },
})
```

**Completion** surfaces as the pod's `exitCodes: #{Str: Int}` output — the
final exit code of each container that **can reach one**, keyed by name. Only
`.onFailure` and `.never` containers are keyed; a `.always` one restarts
forever and has **no key**, so reading it yields `nil`. A key that exists is a
**pending** value until that container's final termination, so you sequence and
gate with plain control flow, keying the specific container:

```scl
// While the exit code is pending, neither branch runs and the rollout waits.
let MigrationFailed = exception(Str)
let serve = if (migrate.exitCodes["migrate"] == 0)
    Container.Pod({
        name: "serve",
        scratch: 1073741824,
        containers: #{ "web": { image: webImage.url, cpu: 1000, memory: 536870912 } },
    })
else
    raise MigrationFailed("The migration failed. See the log of the migrate Pod.")
```

**Keep the `else` when you set `maxRetries`.** On a final non-zero exit,
`raise` fails evaluation and the previous version keeps serving. Without it,
the configuration would omit `serve` and Skyr would destroy the previous pod.

The condition makes `serve` depend on `migrate` without changing `serve`'s
identity. Changing an input such as `webImage.url` still replaces the pod.
On teardown, Skyr destroys `serve` before `migrate`.

A missing key reads as `nil`, so a typo in the container name raises
`MigrationFailed` immediately. A pod with only `.always` containers has an
**empty** `exitCodes` map, so `List.all` over its values returns `true`.
Key the container you mean.

**Cron** is a job pod whose *name* embeds a tick value from `Time.now` (or
`Time.tick(interval, offset)` for an offset schedule like "04:00 UTC daily").
Each new tick is a new resource identity, so the new-named pod is created and
the previous destroyed:

```scl
let tick = Time.now(Time.hour)
Container.Pod({
    name: "hourly-{tick.epochMillis}",
    scratch: 1073741824,
    containers: #{ "report": { image: reportImage.url, cpu: 500, memory: 268435456, restart: .onFailure } },
})
```

Accepted limits: concurrency is **Replace only** (a tick boundary kills a still-
running previous pod — keep `timeout` under the interval), **missed ticks are
skipped** (no catch-up), a pod's recorded history **evaporates one window
later**, and boundaries are **UTC only**. Completion is **at-least-once**, so
**jobs must be idempotent** — a guest reboot or host failure before completion
is recorded re-runs the job. A retained finished pod also retains its
reservation, so cron windows are reclaimed only as their pods are destroyed.
Full reference: `curl -s https://skyr.foo/~docs/jobs.md`.

## Other capabilities

- **Virtual machines.** `Machine.Instance({ name, bootDisk, cpu, memory, rebootPolicy })`
  (`import Skyr/Machine`) requires `bootDisk: Storage.Disk` in the same region;
  there is **no default OS image**. For example, declare
  `let boot = Storage.Disk({ name: "boot", mode: .readOnlyMany({ image:
  "https://images.example.com/guest.qcow2" }) })` (`import Skyr/Storage`),
  then `Machine.Instance({ name: "box", bootDisk: boot, cpu: 1000,
  memory: 268435456 })`. The URL is a placeholder for your compatible image.
  The boot Disk identity contributes to the Machine's trailing name hash:
  changing it creates a new Machine, never a hot-plugged root swap. It cannot
  also appear in `disks`. A writable `.readWriteOnce` boot disk cannot be
  claimed while its holder is running: **stop the holder first**.
  Skyr supplies only a kernel and tiny boot-shim initramfs. The shim finds the
  root by exact virtio serial, mounts **whole-disk ext4**, and switches root
  into the image's `/sbin/init` as PID 1. There is no firmware boot, user kernel
  or loadable module support; virtio, ext4, overlayfs, tmpfs and cgroups are
  built in. A shared `.readOnlyMany` root mounts `ro,noload`; the image's init
  must provide writable runtime state with tmpfs mounts/overlays or copy the
  root into RAM and pivot. No platform overlay or guest agent is injected.
  The image owns init, networking and security. See
  `https://skyr.foo/~docs/machine-images.md` for image authoring and networking.
  The VM runs on a host Skyr picks in the region, reached over its serial
  console and private NICs. `cpu` is **millicores** (100–32000, 1000 = one core),
  reserved and enforced on the host for the whole VMM, including I/O threads.
  The guest sees `ceil(cpu / 1000)` vCPUs: `cpu: 1500` presents two vCPUs
  capped at 1.5 cores of CPU time. Old whole-vCPU values (`cpu: 2`) are
  rejected; use `cpu: 2000` for two cores. `memory` is **bytes**, a whole number of MiB,
  at least 128 MiB. `rebootPolicy` is `.never`, `.onFailure` (default: boot
  again after a panic or crash, not after the guest powers off) or `.always`.
  The size is reserved for as long as the instance exists, running or not; a
  deploy fails with a user-facing reason when no host has room. Changing
  `cpu`/`memory` stops the machine and **fresh-boots** it under the same
  identity (RAM is lost; a stopped machine takes the size and stays stopped);
  changing only `rebootPolicy` never touches the running guest; an unchanged
  declaration (or a rollback to one) does nothing extra. A machine left stopped
  stays stopped — no deploy restarts it. **Power actions are not SCL**: `skyr
  machines start|stop|force-stop|reboot <name>` (or the buttons on the instance's web
  page) act on the machine immediately, authorized on `resource:StartMachine`,
  `resource:StopMachine`, `resource:ForceStopMachine`, `resource:RebootMachine`.
  A short name such as `box` searches all regions of the environment for
  visible Machines. To select a region, use `stockholm:box`. If several
  match, the CLI lists their IDs instead. For names containing `:` or ending
  in `-` and 64 lowercase hex digits, copy the ID from `skyr resources list`.
  Force-stop cuts power immediately without guest cooperation, even during an
  in-flight stop or reboot: unsaved data may be lost and disks may need recovery.
  It requires `resource:ForceStopMachine` independently of `StopMachine`.
  Stop and force-stop leave it stopped
  whatever `rebootPolicy` says (it keeps its reservation); start boots it fresh
  at its declared size; reboot is a fresh boot of a running machine (a stopped
  one must be started). Outputs: `state` (`.running`, `.restarting`,
  `.stopped`), `lastStop` (`reason` `.cleanShutdown`/`.failure`/`.stoppedByUser`,
  `detail`, `bootCount`), `bootCount`, `imageDigest: Str?` (replaces
  `imageVersion`: SHA-256 of the boot Disk's original qcow2, `nil` if created
  blank, not a checksum of subsequent writes), and `kernelVersion` (platform
  kernel/shim of the current or last boot). Fresh boots use the host's current
  kernel; an in-place guest reboot keeps its booted kernel. Outputs refresh
  on the next check, not instantly after an action. Health: running is healthy,
  restarting is degraded, stopped after a failure is failing, stopped cleanly
  or on request is healthy (it is doing what it was told).
  For scheduling, start/stop and failure events, run `skyr resources logs`
  with the ID from `skyr resources list`. The resource's web-app page shows the state
  (and why a stopped machine stopped) and a **serial console** (no guest
  agent; replays the current boot's output, follows the machine into its next
  boot), authorized on `resource:AttachMachineConsole` against the instance.
  There is no CLI console yet.

- **Private networks and internet gateways for machines.**
  `Net.Network({ name, ipv4?, ipv6? })` (`import Skyr/Net`) is a private L2
  network (RFC 1918 /16–/29, ULA /48–/120); machines join it with
  `nics: #{ "eth1": { network: lan } }` (`resource:AttachMachineToNetwork` on
  the network). The image must bring up NICs, process DHCPv4, IPv6 RA and
  stateful DHCPv6, and apply advertised DNS servers. It must also configure
  the service-link NIC (outside `nics`), whose resolver at `169.254.0.2` /
  `fd5c:5c5c:5c5c::2` answers private and public names; this is not internet
  egress. A network alone has no route to
  the internet: `Net.Gateway({ name, networks: #{ "lan": lan } })`
  (`resource:AttachGatewayToNetwork` on each network) gives the attached
  networks one, with a public IPv4 (an Elastic IP) and/or IPv6 address per
  family its networks have; **public addresses stick until the gateway is
  deleted**. A machine opts in with `gateway: gw`
  (`resource:RouteMachineThroughGateway` on the gateway): default routes on its
  NIC on one of the gateway's networks (lowest key), never a reboot. Inbound
  traffic only through ports: `gw.Port({ protocol: .tcp, port: 443, target:
  "10.42.0.17", targetPort: 8443, addressTranslation: .destinationOnly })`
  (`resource:PublishGatewayPort` on the gateway) — same family as the target,
  one per (family, protocol, port); `.destinationOnly` keeps the client address
  (the target must route through the gateway), `.full` also rewrites the
  source. Full reference: the `Skyr/Net` page of the SCL reference.

- **Host-local scratch disks.** `Machine.Instance` also accepts
  `disks: #{ "cache": .scratch(4294967296) }` (bytes), sharing the 16-device
  limit with durable disks. Sizes round up to 512-byte sectors. The device is
  blank initially; the guest formats
  and mounts it. Find it by `machine.disks["cache"]?.serial`, not `/dev/vdX`
  ordering. It survives reboot and Stop/Start on the same host, but **loses all
  contents when the Machine moves to another host**, or the entry/Machine is
  removed. Never use it as durable storage or a boot disk. Capacity is reserved
  while stopped too and charged at the scratch rate where VDC pricing is
  active. Oversized requests fail scheduling. Growing is allowed, shrinking is
  refused; scratch changes reboot a running Machine, leave a stopped one
  stopped, and preserve the serial.
  Guest filesystem growth remains the guest's responsibility.


- **Raw block disks.** Where an operator has enabled a storage pool,
  `Storage.Disk({ name: "data", mode: .readWriteOnce({ capacity: 10737418240 }) })`
  (`import Skyr/Storage`) manages a blank, regional disk. The required `mode`
  is `.readWriteOnce({ capacity, image? })` or `.readOnlyMany({ image })`.
  Writable `capacity` is bytes, a positive multiple of 4194304 (4 MiB), and
  is a grow-only minimum:
  increasing it grows the existing backing; smaller requests and rollback
  never shrink it. Read `effectiveCapacity` for the actual retained size.
  The guest owns partitioning, formatting and filesystem growth.
  `image` is a public HTTPS URL serving a standalone qcow2 (no backing or
  external data files, no encryption), optionally pinned with
  `#sha256=<64 hexadecimal digits>`. Credentials and private/link-local/IMDS
  destinations are refused, including through DNS and redirects; downloads
  have an operator-configured size cap. Skyr fetches only at creation and
  verifies/converts the image before allowing attachment; a failed fetch,
  verification or conversion fails creation. `imageDigest` reports SHA-256
  of the fetched qcow2 bytes, or `nil` for a blank disk. Writable capacity
  must cover the image's virtual size. `.readOnlyMany` derives capacity from
  that size, cannot grow and permits concurrent guest-read-only attachments
  without claim/eject handover. Trusted hosts/Cloud Hypervisor enforce
  read-only access on both backends; LIO additionally write-protects guest
  mappings, while ONTAP uses ordinary writable SAN mappings. Projection has
  an initial provisioner-only writable phase before shared read-only use.
  A mode change or image URL text change (including its pin) creates a new
  trailing-hash Disk identity; capacity is excluded from the hash. Published
  URLs should be immutable and digest-pinned; changing bytes at the same URL
  does not refresh an existing Disk.
  A Disk has an independent lifetime. Writable Disks default to
  `deletionProtection: true`, including existing writable Disks at their next
  transition; read-only image Disks default to `false`. Removing a protected
  Disk's declaration holds deletion for approval. The Disk stays reserved at
  its effective capacity while its deletion is held. Where VDC pricing is
  active, charges continue until approval lets deletion proceed. Even after
  approval, deletion is blocked while any Machine is attached. Operator
  recovery copies may retain historical bytes until their seven-day expiry;
  they are not a customer backup API.
  On an instance serving the disk-capable Machine frontend, attach it with
  `Machine.Instance({ name: "db", bootDisk: boot, cpu: 1000, memory: 268435456,
  disks: #{ "data": .disk({ disk: data }) } })`, using a separately declared
  compatible boot Disk as above. Confirm the deployed reference
  before using it: both an operator-enabled pool and storage-capable compute
  hosts are required. Disks and Machines must be in the same region; a writable
  Disk has at most one attachment. Neither mode permits duplicate keys for
  the same Disk on one Machine, including a Disk already used as `bootDisk`.
  A running boot-disk holder must be stopped before another Machine can claim
  that writable Disk; the data-disk hot-plug rules do not override this.
  Moving a writable data Disk releases the previous binding before preparing the new one;
  it does not copy or recreate its bytes. Disk use checks
  `resource:AttachMachineToDisk` against that Disk's full QID.
  By default attachment changes on a running Machine stop it, apply all disk
  and NIC changes, then boot it once. `hotPlug: true` opts an entry into live
  add/eject; an ignored eject fails convergence after a finite wait, and a
  user Stop followed by ordinary reconciliation can unblock it. An unreachable
  source is never permission to take over. Stopped Machines stay stopped.
  Growth is live regardless of `hotPlug` and preserves the attachment serial;
  guest partition/filesystem growth remains manual. Machine replacement does
  not delete the independent Disk. The web app's Disk and Machine panels
  (API `Resource.diskInfo` / `Resource.machineDisks`) show effective and
  reserved capacity, the attachment, host- versus guest-seen capacity while a
  resize converges, storage-path health (Healthy / Reconnecting — I/O paused /
  Failed — I/O failing, with a Machine incident) and cumulative host I/O
  counters, which reset on a new attachment, host restart or move. The Disk's
  resource log records lifecycle, attachment and storage interruption/recovery
  events. Full reference: the `Skyr/Storage` and `Skyr/Machine` pages of the
  SCL reference.

- **Volumes.** `Container.ephemeralVolume({ files, size, name, medium })` is
  Pod-local storage living and dying with the pod: `medium: .memory` (the
  default, guest tmpfs; `size` caps it, at least 1 MiB and the seed's size,
  and pages a container writes count against **that container's `memory`
  limit**) or `.scratch` (a directory on the pod's scratch, sharing
  `Pod.scratch`; no `size`, literal seeds only; survives a same-host reboot,
  blank after the pod moves). `medium` is part of the pod's identity. It is
  optionally seeded with `files: #{ "<path relative to the mount root>": .literal("…") }` — values are
  the same two arms as `env` (`.literal(…)`/`.secret(ref)`, secrets only in
  memory volumes), and a bare string is a type error (see the Caddy example).
  **Mounting a seeded volume is how files reach a container** — there is no
  pod-level file input. Mount via a container's `mounts` dict keyed by absolute
  path: `#{ "/data": { source: .volume(v) } }`, with optional
  `readOnly`/`subPath`/`permissions`/`userId`/`groupId`; every mount of one
  volume must agree on mode and owner. Seed content of a volume that is only
  ever mounted read-only is re-projected live when it changes; any other volume
  or mount change replaces the pod. For durable data mount a
  `Storage.Disk` from the Pod's region instead:
  `#{ "/data": { source: .disk(data) } }`, which needs
  `resource:AttachPodToDisk` on the Disk. Several containers may mount one Disk; on rollover SCO ejects it
  from the old Pod before the new one starts, and a guest that does not release
  it blocks the successor rather than being force-stopped. Removing a Pod does
  not by itself delete its Disk. Removing a protected Disk's own declaration
  holds deletion for approval (see Raw block disks above).
- **Privilege.** Every container in a Pod gets its own mount, PID and cgroup
  namespaces and a writable overlay root whose upper layer lives on the Pod's
  `scratch` (so root writes count against `scratch`, not `memory`, and fail with
  `ENOSPC` when it is full). By default it has the Docker-default capability set
  and minimal private devices. `privileged: true` grants the full capability
  set, the VM's `/dev` — `/dev/kvm` included, so a nested hypervisor runs — and
  a writable delegated cgroup subtree for nested runtimes. Neither mode installs
  a seccomp filter, and all containers share the VM's network namespace. It is
  safe to offer because the Pod is its own VM, which is already the tenant's; there are no
  finer knobs. Changing it **recreates** the pod. Declare a `Storage.Disk` mount
  for anything that must persist.
- **Secrets.** Every secret is **owned by a resource** and sealed in the
  secrets vault; SCL only ever holds a `Secret.Ref` (`enum { .version(Str) }`,
  a pinned Secret Version QID, never plaintext). Generators emit one:
  `PKI.*PrivateKey.pem`, an ACME account's credentials,
  `IAM.ServiceAccount.privateKey`, `Random.Password.result`, and any
  Terraform output the provider flags sensitive. A value a **person** supplies
  (a third-party API token, a password issued elsewhere) is a secret knob:
  `let apiKey = Knob.Secret({ name: "api-key", description: "…" })` — no
  `default` (it would be plaintext in git), `apiKey.value : Secret.Ref`,
  **pending** until set, so it gates dependents like any defaultless knob (no
  incident; fresh/PR environments start unset). Set it with
  `printf '%s' "$KEY" | skyr knobs set api-key` (piped stdin, one trailing
  newline dropped), a hidden prompt on a TTY, or `--from-file PATH` (bytes
  verbatim — use it for keys/binary); an argv value is **refused**. Setting it
  again rotates (a byte-identical re-set of the current value is a no-op);
  `skyr knobs unset api-key` clears it back to pending (converged consumers keep
  the version they hold). The web env **Knobs** tab has the same write-only
  control. Everywhere a value may be sensitive it is written `.literal("…")` or
  `.secret(ref)` — pass `.secret(apiKey.value)`, `.secret(key.pem)`,
  `.secret(password.result)`; a PKI/ACME `privateKey` input takes the bare ref
  (`privateKey: key.pem`). Four places take `.literal`/`.secret` values: a
  pod's or container's `env`; an ephemeral volume's `files` seed, mounted into
  the containers that need it (the only route for a value that can't be an env
  var — TLS keys, keytabs, anything binary); an `HTTP.Resource` request's
  header, query and form values, plus any depth of a `.json` body; and a
  Terraform provider's marked credential fields (`Skyr/AWS` `accessKey`/
  `secretKey`). For a pod, only the references are stored; each is resolved
  when a container starts (and again on a live re-projection) and handed to the
  guest over its private platform connection, living only in guest memory
  (environment, memory volumes) — never on scratch. For a request it is resolved
  immediately before it is sent. Plaintext never enters git, the stored
  resource inputs, or any log Skyr writes (a workload that prints its own
  secrets is not redacted); a missing `secret:View` fails the pod's
  creation with an error naming the secret, and a secret that cannot be
  resolved later keeps its container from starting, retried with backoff; a volume seeded with any secret is mounted owner-only (`0700`/`0600`, overridable with an
  explicit `permissions`) under the mount's `userId`/`groupId`, root by
  default. **IAM:** `secret:View` is the only secret verb — it covers
  consuming (resolving a ref at materialization), listing metadata, and
  revealing plaintext, checked against the version-less
  `<resource QID>!<name>` (`!value` for a knob, `!pem` for a key, `!result` for
  a password). Sealing, rotating and clearing a resource's own secret — setting
  a secret knob included — is `resource:Update` on the owning resource; there
  is no secret write verb. The default `Super` deployment role covers all of it
  in its own org; a narrower deployment role needs e.g. `IAM.Policy({ name:
  "read-secrets", subjects: [deployer.qid], verbs: ["secret:View"], objects:
  ["<org>/<repo>::*!*"] })`, or the consumer fails to materialize, naming the
  secret. Anchor object patterns with `::` — a bare `"<org>/<repo>*"` also
  matches `<repo>front`. There is no narrower "metadata only" grant, so a
  wildcard `secret:View` over a repo is an export grant for every value in it,
  and anyone who can `assumeRole` into that deployment role has it too.
  **Sharing** one secret across environments or repos: a repo may not depend on
  itself, so declare the `Knob.Secret` at the top level of a *separate*
  repo, export it, add that repo to the consumer's `Package.scle`
  (`"Org/Shared": "main"`), `import Org/Shared/Config`, and pass
  `.secret(Config.apiKey.value)`; the owning org grants the consumer's
  deployment role `repository:View`/`environment:View`/`resource:View` plus
  `secret:View` on `<knob QID>!value`. **Inventory and reveal:**
  `skyr secrets list [--environment <env>]` lists every secret owned by an
  alive resource in the environment (metadata only: name, owning resource,
  created, digest, version QID), filtered per row by `secret:View`;
  `skyr knobs list` shows a set secret knob's version QID in its value column
  (`versionQid` in JSON). `skyr secrets get <version-qid>` prints one value
  (raw bytes, no trailing newline) for a caller holding `secret:View` —
  `--encoding openssh` converts a generated ed25519 PKCS#8 key, and a value
  with control characters is refused on a terminal, so redirect it. The web
  env **Secrets** tab is the read-only inventory with a per-row reveal. Values
  are capped at 64 KiB and must be non-empty. **Rotation** reaches consumers on
  the next reconcile pass as a new version QID: in `env` the pinned version is
  part of the pod's identity, so the pod is **recreated**; in a read-only
  volume seed the content is identity-excluded, so the new plaintext is written
  into the running pod **with no restart** — except for a volume mounted
  writable anywhere in the pod, whose seed is identity and recreates it.
  Live delivery is not atomic and a process that reads its files once at
  startup never sees it: bump the volume's `name` to force a fresh pod. Old
  versions stay resolvable; there is no version history or rollback.
- **Knobs.** `Skyr/Knob.{Text,Toggle,Integer,Choice,Secret}` are manually
  provided, per-environment values a human turns out of band — a feature flag,
  a banner string, a worker count, a deployment mode, an API key (`Secret`, see
  Secrets above). Declare one like any resource
  (`Knob.Integer({ name: "workers", default: 4 })`,
  `Knob.Choice({ name: "mode", choices: [.blue, .green], default: .blue })`) and
  read its `.value`, the effective value: the supplied value, else the declared
  `default`, else **pending**. A knob *with* a `default` resolves immediately; a
  knob *without* one holds `.value` pending, gating every dependent that reads it
  (they show as not-yet-created, no incident) until someone supplies a value —
  "awaiting input" is a first-class state, not a stuck rollout, and the
  deployment log names each open gate (`Waiting for user input: knob <name> —
  <description>`, once per gate, re-announced if the knob is later cleared),
  alongside a `Waiting to declare <resource>` line for each dependent the gate
  is holding back. The open gate is also a **hold** on the deployment itself
  (`skyr deployments list`'s `HELD` column, `Deployment.status.holds`), which is
  where to look when the log has scrolled past.
  Turn a knob with
  `skyr knobs set <name> <value>` (plain argv for every type but `Secret`; env
  from ambient context or `--environment`) or the web env **Knobs** tab (`~k`);
  `skyr knobs list` shows effective values and provenance, and `skyr knobs unset`
  clears non-destructively (converged dependents keep their last value). A set
  flows into the deployment on the next reconcile pass, rolling dependents —
  converge-plane, no hot reload. `Choice` offers a fixed set of concrete values
  and a consumer switching over its `.value` narrows exhaustively over them; a
  `Choice` selection is set by its rendered form (`skyr knobs set mode green`).
  Give non-secret knobs a `default` if you deploy to ephemeral/PR environments,
  which start unset. Turning a knob needs `resource:Update` on it; reading needs
  `resource:View` (the ordinary resource verbs); revealing a `Secret` knob's
  value needs `secret:View` on `<knob QID>!value`.
- **`Artifact.File({ name, contents, mediaType })`** stores a file and
  returns a download `url` — useful for exposing generated config, reports, or
  deployment metadata. The URL is
  `https://artifacts.<region>.<apex>/<artifact QID>` (percent-encoded), where
  the artifact QID is the File's resource QID plus `~file`. It carries no
  signature and does not expire. Fetching it needs only `artifact:Download` on
  that QID: send an organization token as `Authorization: Bearer …` (no header
  acts as `Anonymous`; a bad or expired token is `401`; denied or absent is
  `404`). `contents` is a resource input, so `resource:View` still reveals it.
  Changing `name`, `contents` or `mediaType` makes a new File with a new URL;
  the old sticky one keeps serving, even after its environment is deleted,
  until it is deleted by hand or with its repository, organization or account.
  Either removes the stored bytes. See <https://skyr.cloud/~docs/artifacts/> for a
  service-account download example.
- **`HTTP.Resource({ name, state?, create?, check?, update?, delete? })`**
  manages anything an HTTP API exposes: one request per lifecycle transition,
  each transition's response back as `created`/`checked`/`updated`. `create`
  is a literal `HTTP.Request`; the other three are
  `fn(HTTP.Responses?) HTTP.Request?` thunks called with what the resource
  already stored, so a request can be addressed by the id the create response
  carried — they return `nil` until one exists, and the pass after the create
  stores them. A stored `check` makes the resource volatile, re-sent every
  `checkInterval` (1 min default, 5 s floor); a `vanished` status (`[404]` by
  default) means the remote resource is gone and Skyr rebuilds it. `update` is
  sent when, and only when, the value `state` renders to changes — fold what a
  check observed into `state` to repair remote drift, never an `ETag`-style
  marker or the updates never stop. A `delete` that needs the create response
  leaves the resource durable until it is stored, so a teardown in that window
  is held for approval. Header/query/form values are `.literal("…")` or
  `.secret(ref)` (secrets may also sit inside a `.json` body); plaintext never
  enters SCL, the stored inputs or the logs. Resolution needs `secret:View` on
  the consumed secret like every other consumer (see Secrets above), a
  credential the API echoes back is stored and quoted as `<redacted>`. A
  prior-independent `create` + `check` that just GET the same URL is the
  fetch-a-document shape. Hosted
  deployments reach public destinations only: `http`/`https` URLs, with
  requests to loopback/private/link-local addresses refused (including
  hostnames or redirect hops resolving to them); requests time out after 30s
  and the stored responses are capped at 4 MiB together.
- **`PKI.*`** — `ED25519PrivateKey`/`ECDSAPrivateKey`/`RSAPrivateKey`,
  `CertificationRequest`, `CertificateSignature`: build self-managed
  certificate chains (CAs, client certs, internal TLS) entirely in-config.
  An `RSAPrivateKey` `size` outside 2048–16384 bits raises
  `PKI.InvalidPKIInput` at evaluation time, failing at the offending call
  rather than at the plugin.
- **`PKI/ACME.*`** — publicly-trusted TLS certificates over ACME (RFC 8555, the
  Let's Encrypt protocol). An `Account` yields `DNS01Certificate` (composes with
  `Skyr/DNS`, does wildcards) and `HTTP01Certificate` (you serve the token)
  sub-constructors; Skyr drives order → challenge → issue → renew with no
  imperative steps and renews with no gap.
- **`Random.*`** — values drawn once and then stable across deploys, redrawn
  only when an input changes. `Int({ name, min, max })` takes optional bounds,
  defaulting to `0` and `4294967295` (2^32 - 1); state *both* to draw from a
  range outside those, since a single bound contradicting the other's default
  raises rather than silently swapping the two. It is a range for identifiers,
  not a secret — use `Password` for anything that must resist guessing.
  `Adjective({ name })` and
  `Noun({ name })` draw a word from a built-in dictionary, for names a human
  reads (`"{adjective.result}-{noun.result}"` → `brave-otter`); having no
  inputs, neither ever redraws. `Password({ name, length, special })` generates
  a password and **seals it into the vault** — its `result` is a `Secret.Ref`
  to the sealed value, never the password, so pass it wherever a secret
  reference is accepted (`.secret(password.result)`); sealing needs
  `resource:Update` on the password resource, and whatever consumes it needs
  `secret:View` on `<password QID>!result`, or the seal succeeds and the
  consumer fails later. `length` defaults to 32 and
  `special` to `.allow(["-", "_", "!", "@", "#", "+", "/"])`; `.disallow` means
  letters and digits only. A `length` outside 1–1024, or a `special` entry that
  is not a single character, raises `Random.InvalidRandomInput` at evaluation
  time, failing at the offending call rather than at the plugin.
- **`IAM.Role`/`IAM.Policy`** — org-scoped authorization: a `Role` is an
  empty subject; a `Policy` grants `subjects` (role QIDs) `verbs` over
  `objects`, all `*`-pattern matchers, default-deny. A repo's deployments
  act as its deployment role (default `Super`). A subject may **not**
  wildcard its org identity: a `*` before the first `/` or `::` — a bare `*`
  included — is rejected at authoring time, so name each org (a `*` past the
  org, like `"acme/*"` for every role the org declares, is fine). The one bare-string
  subject is `Anonymous`, the
  global sentinel meaning *anyone at all*: naming it publishes the
  granted reads to the public — and `repository:View` on it makes the source
  cloneable over `ssh://nobody@host/org/repo` — reaching every caller alike,
  signed out, signed in elsewhere, or a member of the org acting as a narrow
  role, while only a small read allowlist ever takes effect for it. Full model — matcher semantics, object
  shapes, what each verb gates, the anonymous surface:
  `curl -s https://skyr.foo/~docs/iam.md` and `…/~docs/iam/public-access.md`.
- **`IAM.ServiceAccount({ name, role })`** — a **service account**: the third
  kind of principal, a non-human identity an external system (CI, a bot, an
  agent) signs in as with a role of its own instead of borrowing a person's.
  Outputs `qid` (its full resource QID — that *is* its account name at every
  sign-in surface, so renaming the resource is a different account),
  `privateKey` (a `Secret.Ref` to a generated Ed25519 key, sealed into the vault
  on creation and never in resource state — read it out with
  `skyr secrets get <its version qid> --encoding openssh`, the QID shown by
  `skyr secrets list`), and `publicKeyPem`.
  `role` is a role QID and may name **another org's** role; the account is a
  member of the *role's* org, not the declaring one, and its standing is that
  role's, only there. Declaring one needs the declaring repo's deployment role
  to hold `role:AssignAsRootRole` on the role — decided in the **role's** org,
  which is that org's opt-in, and it is the *only* check (no
  `organization:InviteMember` beside it) — plus `resource:Update` on the account
  resource to seal its key (`secret:View` on
  `"<org>/<repo>::*:Skyr/IAM.ServiceAccount:*!pem"` only to read it out). Sign in with
  `skyr auth signin --username '<qid>' --key <pkcs8-or-openssh-key>`; over git
  the QID is the SSH username **percent-encoded** — once in the scp-style
  remote (`<encoded-qid>@host:org/repo`), twice in an `ssh://` one, since git
  URL-decodes that form before parsing it. Build the remote from that rule, or
  read `Repository.sshUrl` **while signed in as the account**
  (`skyr api query '{ organization(name: "<org>") { repository(name: "<repo>")
  { sshUrl } } }'`); never copy the clone URL a browser shows, which is
  composed for whoever is signed in there — an account has no browser sign-in,
  so that URL carries a human's username. Sessions get no refresh token
  (re-signing in is the refresh), and credential management, the assistant,
  notifications, org creation and the about-yourself surfaces (profile, and the
  membership listing behind `skyr org list`) refuse an account outright —
  everything an org owns is decided by policy as usual. Rotation = destroy +
  re-declare;
  removal = delete the declaration and deploy, which unregisters it
  (`skyr resources delete` is refused — only the declaring deployment may —
  and there is no membership mutation for it).
- **`Rollout.Group({ name, members })`** — groups the resources created
  inside its `members` closure under one parent resource, giving them a
  shared handle in the resource tree.
- **`Rollout.Version({ name, major, minor?, patch? })`** — a
  `major.minor.patch` number that advances itself. Wire anything hashable
  into a tier (a string, a record, a path — `major: ./src` means "bump the
  major number whenever anything under `src` changes") and that tier's
  counter goes up by one on the first deployment where its content differs
  from the deployment before. Creates at `0.0.0`; the *most significant*
  changed tier wins, advancing by one and zeroing every lesser tier;
  starting to track a tier or dropping one counts as a change of it; a
  deployment that changes nothing never bumps. Outputs are exactly
  `{ major: Int, minor: Int, patch: Int }`; render them with
  `Rollout.formatVersion(version)`. `name` is the whole identity, so
  renaming replaces the resource and the replacement restarts at `0.0.0` —
  there is no way to set or roll back a number. Use it for image tags,
  release labels, or anything that should move when content moves. In
  `skyr check` and the REPL, paths carry no content identifier,
  so a path-backed tier never advances locally — that only happens on a
  real deployment.
- **`Rollout.ReplicaSet({ name, count, replica, maxSurge?, maxUnavailable? })`**
  — `count` copies of one function, rolled a few at a time. `replica` is
  called once per replica with `{ rev: Str }` and whatever it returns is
  collected into `.replicas`; name what it builds after `rev` so two
  revisions can be alive at once. Replicas are **cattle**: each is built at
  one *generation* and destroyed at it, never updated in place, so there is
  no stable per-replica identity (no volume that survives a roll).
  A generation is the replica function's identity — its code *plus
  everything it reads* — so a changed image URL or secret version rolls the
  set with the source untouched, and a set whose function reads a resource
  that has not materialized simply holds until it has.
  `maxSurge` (default `1`) is how far above `count` the set may go;
  `maxUnavailable` (default `0`) is how far below it may fall; both zero is
  refused. Plan capacity for **`count + maxSurge` live replicas** during a roll:
  the set waits for retirement to finish before admitting another replica.
  Sticky resources and resources held for deletion approval do not hold a
  slot, but may still consume capacity or quota. `maxUnavailable` limits
  teardowns in flight to `max(1, maxUnavailable)`; a larger surge lets more
  replacements start in advance, not more teardowns. Mid-roll `.replicas`
  deliberately holds both generations, so a DNS record or member list over
  the whole set stays complete. A replica counts as up only once everything
  it is made of has materialized — and where a resource can say whether it
  *works*, materialized includes having been seen working: a pod counts once
  its addresses are allocated, its finishable containers have finished, and
  its `health` has resolved. A container that keeps the pod alive must be
  running or have finished its work (a clean exit for an `.onFailure` job,
  any exit for a `.never` one). Every probed container must be ready. Return
  the whole pod from `replica` to **hold** the roll if a replacement never
  gets ready. A probe that never passes can hold a roll without opening a
  `Crash` incident. The gate is one-way: a replica that has stood is not
  retired if it later becomes unhealthy. The set is volatile (deployment stays `Desired`)
  until it settles. Everything a replica builds is a sub-resource of the set.
  `name` is the whole identity — renaming rebuilds from scratch,
  while `count: 0` keeps the set and holds nothing. A deployment paces the roll
  automatically.
- **`Rollout.Rollback({ reason? })`** — declaring it asks the platform to roll
  this deployment back; see the rollback section above for the identity rules,
  the required `environment:Rollback` grant, and the inert-deployment hazard.
  Note the braces: `Rollback({})` is the no-reason form and `Rollback()` does not
  compile.
- **`Resource.Definition<T>("Name")`** — define your *own* resource type
  whose backend is SCL. One repo declares a typed definition and exports its
  `.Resource` constructor; other repos in the **same org** import the module
  and call the constructor to register instances (cross-org imports compile in
  general, but a cross-org instance registration is rejected at transition
  time); the defining repo reads every live
  instance back as `def.instances: [T]` and folds them into its own resources
  (e.g. one repo collects ingress rules that many app repos declare). Instances
  are content-addressed by payload and write-only (no return channel to the
  caller in v1), and the collected set refreshes automatically — so a
  definition is volatile and its deployment never settles into `Up`. A consumer
  scopes to a definition through its `Package.scle` dependency pin; pin it to a
  branch or tag, not a commit hash.
- **`Skyr/AWS/*`** — resources in *your own* AWS account (billed by AWS, not
  Skyr), surfacing the Terraform AWS provider as one module per AWS service
  (`Skyr/AWS/Cognito`, `Skyr/AWS/S3`, …); import only the services you use.
  Each service module exports `provider(config)` — bind it once with `region`
  plus `accessKey`/`secretKey` as `.literal(…)`/`.secret(ref)` values (same
  secret machinery as pod `env`), then call constructors off the bound
  provider, e.g. `cognito.UserPool("customers", { name: "acme-customers" })`.
  Not all Terraform types are available. For example, you can read an existing
  S3 bucket with `s3.ReadBucket("logs", { bucket: "acme-logs" })` but you
  cannot create one with `Skyr/AWS/S3`. The first positional
  argument is the Skyr identity (renaming = destroy + create), and inputs the
  provider deems non-updatable also replace on change, mirroring Terraform's
  requires-replace. Field names come from the provider's own schema — trust
  editor completions/hover over guessing. A value the provider *returns* and
  flags sensitive is sealed into the vault as the resource's own secret and its
  output carries a `Secret.Ref`, not the value — and so does the
  provider state Skyr stores, which resolves the reference back on each
  reconcile (so the repo's deployment role needs `resource:Update` to seal
  and `secret:View` to resolve back, the same two a `Skyr/PKI` key needs —
  a `Read*` data source seals the same way but keeps no state to reconcile
  from, so it wants only `resource:Update`);
  a sensitive value of any other shape than a string has no output field at
  all. An output that
  echoes back a secret you *supplied* — a connection string built around a
  password — reads `nil` for the same reason: no output serves secret material.
  (`HashiCorp/Random` is the same machinery wired only into the local dev
  harness; for a password, prefer first-party `Skyr/Random.Password`, which
  seals the same way and is served in every cell.)

Exact inputs/outputs for the first-party modules live in the generated module
reference — look them up rather than guessing (see below).

## Watching a rollout

```sh
skyr deployments list             # states + rollback provenance of this repo's deployments
skyr deployments logs --follow    # stream deployment progress in real time
skyr deployments logs --env staging --follow  # follow only staging
skyr resources list               # resources in the current env (DELETION column)
skyr resources list --env staging
skyr resources logs Skyr/Container.Pod:web
skyr resources logs -f stockholm:Skyr/Container.Pod:web
skyr resources approve-deletion Skyr/HTTP.Resource:subscription
```

A rollout is done when the deployment reports converged — state `Up`, or
`Desired` with all resources settled if anything is volatile (see the
lifecycle section). `skyr resources list` shows per-resource state; JSON
output (`--format json`) is the reliable way to script against either.

**Naming a resource.** Every command that takes one accepts any tail of the
resource QID `org/repo::env::region:Type:name`, completing the rest from
`--org`/`--repo`/`--env` (or the git checkout):

| Argument | Completed |
|---|---|
| `acme/shop::main::stockholm:Skyr/Container.Pod:web` | nothing |
| `main::stockholm:Skyr/Container.Pod:web` | org/repo |
| `stockholm:Skyr/Container.Pod:web` | org/repo, env |
| `Skyr/Container.Pod:web` | org/repo, env, region |

The `org/repo::env` head drops from the left only; the region is independent and
may be dropped from *any* of these (it then defaults to the repository's region,
which is not necessarily the org's home region). Types are always
plugin-qualified — `Skyr/Container.Pod`, never `Container.Pod`. Because every
wire parameter comes from the identifier rather than from flags, a fully-spelled
QID reaches another repo/env/region with no flags at all.

`skyr resources list` prints the reverse: its ID column is the shortest tail
that names each row **from the invocation that printed it, flags included** — so
rows listed under `--env staging` must be pasted back with `--env staging` (or
with the environment spelled into the identifier). The region is always shown.
`--format json` carries the full `qid` instead, which is what to script against.

To reach a pod's TCP listener from the local machine, forward it over SSH:
`skyr port-forward <Pod> <remote-port> <local-port>`. Paste the pod's ID from
`skyr resources list`, or leave the type and spec hash out:

```sh
skyr port-forward stockholm:Skyr/Container.Pod:web-3c6e542590f0cc60 8080 8080
skyr port-forward web-3c6e542590f0cc60 8080 8080
skyr port-forward web 8080 8080
```

Both forwarding and exec target `Skyr/Container.Pod`.
The `-3c6e542590f0cc60` is a hash of the pod's spec: it changes whenever the pod
does. Both commands match a name with the hash left out against existing pods
— the third line above. Anything that resolves exactly is used as it stands;
a name several resources answer to is reported with the candidates listed as
pasteable identifiers.

Forwarding is TCP-only, with a remote port from 1 to 65535. It connects to
`127.0.0.1:<remote-port>` in the pod's shared network namespace, so a listener
in any container can receive it, including one bound only to loopback. No
gateway port, public exposure or data NIC is needed. Permission is
`resource:ForwardPodPort` on the **pod's QID**, not an individual port resource.
A stopped or completed pod is refused with an error; forwarding does not
restart it.

The edge to tunnel through is the git server of the checkout you run from;
override with `--scs-address host:port`, and outside a checkout an explicitly
set `--api-url`/`SKYR_API_URL` names the instance (port
22), falling back to `skyr.cloud:22`. `exec` picks its edge the same way, and
every SSH connection the CLI makes is held to the host keys the instance's API
publishes — a mismatch is a hard error naming both keys, never a prompt.

To run a command — or get an interactive shell — inside a running container,
without exposing a port or requiring a data NIC:

```sh
skyr exec web                           # a shell in the pod's only container
skyr exec web -c app ls -l /app         # a named container, and one command
echo 'select 1' | skyr exec db psql     # a pipe: input streams in, no terminal
```

Everything after the pod belongs to the command, so put `--` after the pod when
the command's own first word looks like one of `skyr exec`'s flags. A pod with
one container needs no `-c`; one with several is not guessed at, and the error
lists the names. Interactivity is detected rather than requested: input is
forwarded because there is input, and a terminal is allocated only when the
calling process is attached to one at both stdin and stdout (`--no-tty` and
`--no-stdin` opt out), so driving this from a script needs no flags. The
command's exit code is `skyr exec`'s, verbatim; every way `skyr exec` *itself*
fails exits **255** instead, which is how a script tells "the command exited 1"
from "the command never ran". A pod that was never created, has been destroyed,
or is stopped or completed is refused with an error. An unreachable guest
also fails the session; neither operation restarts the pod.

Exec is authorized on `resource:ExecInPod` against the pod — a separate and far
broader grant than `resource:ForwardPodPort`, since a command inside a container
reaches that container's environment and mounted secrets.

## When a rollout goes wrong

Failures surface as **incidents** — durable records that open when something
is wrong long enough to matter, close automatically on recovery, and email
every member of the owning org on both events. Removing the offending
resource from the config also counts as recovery. The category names the
user-visible consequence, least to most severe:

| Category | Meaning |
|---|---|
| `TestFailure` | The commit failed its own tests, so Skyr rolled out nothing. Whatever was already deployed keeps serving. |
| `BadConfiguration` | Skyr refuses to roll out config it determined invalid. The system works; the config doesn't. |
| `CannotProgress` | The entity is stable, but something derived/dependent could not be applied. |
| `InconsistentState` | Reality drifted from config and reconciliation can't close the gap. |
| `Crash` | The thing is misbehaving with user-visible downtime. |

The badge on a deployment or resource is the **worse** of two readings: what
its open incidents say about Skyr's ability to operate it, and what the last
check said about whether the live thing is working. For a pod the second is a
real judgment, mirrored in its `health` output (`.healthy`/`.degraded`/
`.failing`, pending until the pod has first been ready):

- **Down** (`.failing`, a `Crash` incident): a container could not start — an
  image that would not pull, a secret that would not resolve (both retried with
  backoff, reading down meanwhile), or scratch exhausted (terminal); a
  keep-alive `.onFailure` job that spent every retry without a clean exit (it
  stays down after the pod finished); a mounted Disk claimed by
  another pod or lost; a pod whose machine stopped before its final status was
  recorded. The message points at the pod log for the details.
- **Degraded** (`.degraded`, no incident, and it *closes* open ones): a
  container restarting after a failure; a probe that has not passed on this
  attempt or has lost readiness; a guest that is not responding or has not
  yet accepted the current configuration.

A pod whose machine disappeared is re-created silently rather than reported as
a crash. A pod that has never been ready keeps `health` pending and does not
count as standing for a `ReplicaSet` that returns the whole pod. Look at its
badge and logs to see why it isn't ready: failed probes do not open incidents.

An **uncaught SCL exception** during evaluation — unwrapping a `nil`, an
out-of-range constructor input, any top-level `raise` your config doesn't `catch` —
opens a `CannotProgress` incident carrying the exception's message, so a missing
input surfaces on the deployment instead of silently stalling.

Other evaluation errors, such as division by zero or naming an unserved
region, open the same `CannotProgress` incident with the same backoff.
**Evaluation is not a transaction.** As Skyr evaluates a Desired deployment,
it can create, update or take ownership of resources, even those the previous
deployment uses. An error does not cancel requests already sent or roll back
those changes. A pass that stops at an evaluation error destroys nothing and
grants no terminal handoff of a replica member.

**Exhausting the per-pass resource budget** is also an evaluation error.
Each evaluation runs under a generous ceiling on work, memory, and wall-clock
time (ten seconds by default).
A runaway loop or an enormous value (`List.range` over billions, a string
repeated to gigabytes) fails with an incident naming the limit hit. Two further
limits are fixed rather than granted: how deeply the *built-in* higher-order
functions (`List.map` and its kin) may nest inside one another, and how deeply a
single *value* may nest — a list inside a list, a record field holding a record,
a function closing over a function. A program's own functions do not count
against the first, recursion included, and real configuration reaches neither:
the value bound is some forty levels, which a program reaches only by wrapping a
value per call, never by writing one out. A budget
failure is *not* an SCL exception — `try`/`catch` cannot intercept it; the fix
is to bound the work each pass does.

A **`TestFailure`** incident means the commit's own tests did not pass, so the
deployment applied nothing (see the lifecycle section). Its message is the run's
summary — `3 of 12 cases failed`, or the reason a run produced no summary at
all, such as an exception raised outside every case. The per-case detail is in
the **deployment log**, written once at the pass that decided the verdict, one
entry per failing case:

```
fail  podName › when it disagrees
        toEqual: expected "main-web", got "main-api"
        at [fn] (acme/shop/Main 15:3,15:58)
        …
```

(The trace runs on for as many frames as the call had, and the log adds its
usual timestamp and severity prefix.) `fail` is an expectation the case did not
meet, `raise` an exception it let escape, and `await` a case that reached no
verdict at all. Reading a resource is **usually a `fail`**, not an `await`: a
test run holds no resource state, so every resource output is pending, and an
expectation over one is a `fail` whose `actual` is `<pending>` — only a case
that made no expectation and merely computed from a resource is an `await`.
Both name the resource awaited. The same lines come out of `skyr test` locally,
which is where to reproduce and fix it.

Incidents are listed on the website at `/<org>/~i` (the CLI doesn't surface
them). For diagnosis: `skyr deployments logs` shows evaluation and rollout
errors (a `BadConfiguration` usually reproduces locally with `skyr check`, a
`TestFailure` with `skyr test`); `skyr resources logs Skyr/Container.Pod:web`
shows a specific resource. A pod's log carries three sources: container
stdout/stderr (`source=pod`, with `stream` and `container_name`), the guest
agent's own messages (`source=agent`: image pulls, OOM kills, Disk and scratch
formatting and growth, Disk ejects, restart backoff, scratch exhaustion with
the capacity it needed), and the hidden machine's host events. The guest buffers
logs boundedly and drops the oldest rather than block a workload, marking the
gap.

## Looking up documentation

The instance serves its docs as raw markdown, ideal for fetching and
grepping:

```sh
curl -s https://skyr.foo/llms.txt                    # index of all doc pages
curl -s https://skyr.foo/~docs/deployments.md        # environments, lifecycle, supersession, failures
curl -s https://skyr.foo/~docs/deployments/approvals.md    # pushing for approval, protecting an environment
curl -s https://skyr.foo/~docs/deployments/rollbacks.md    # rolling back, by hand and from configuration
curl -s https://skyr.foo/~docs/deployments/replica-sets.md # Rollout.ReplicaSet and pacing
curl -s https://skyr.foo/~docs/resources.md          # identity, region, lifecycle, repair, reads
curl -s https://skyr.foo/~docs/resources/dependencies.md        # pending values, conditions, why a rollout waits
curl -s https://skyr.foo/~docs/resources/deletion-protection.md # durable resources, approving a held deletion
curl -s https://skyr.foo/~docs/containers.md         # Pods: sizing, scratch, files, probes, health
curl -s https://skyr.foo/~docs/containers/images.md  # building images, public images, the registry
curl -s https://skyr.foo/~docs/containers/debugging.md # logs, exec, port-forward
curl -s https://skyr.foo/~docs/jobs.md               # restart policy, jobs, cron-style scheduling
curl -s https://skyr.foo/~docs/machines.md           # Machines: size, disks, power, console
curl -s https://skyr.foo/~docs/machine-images.md     # building and publishing a boot image
curl -s https://skyr.foo/~docs/storage.md            # Disks, growing them, backups
curl -s https://skyr.foo/~docs/networking.md         # networks, gateways, ports, private DNS, sharing
curl -s https://skyr.foo/~docs/networking/https.md   # your own domain with a certificate, end to end
curl -s https://skyr.foo/~docs/status.md             # health, incidents, notifications
curl -s https://skyr.foo/~docs/secrets.md            # secrets: resource-owned, Knob.Secret, consumption, sharing, IAM
curl -s https://skyr.foo/~docs/knobs.md              # knobs: the five types, awaiting-input gating, skyr knobs CLI
curl -s https://skyr.foo/~docs/deletion.md           # deleting repos, orgs, and accounts
curl -s https://skyr.foo/~docs/cross-repo-imports.md # depending on another repo, and sharing resources with one
curl -s https://skyr.foo/~docs/iam.md                # permissions: roles, policies, matchers, verbs
curl -s https://skyr.foo/~docs/iam/service-accounts.md # an identity for CI, and pushing from it
curl -s https://skyr.foo/~docs/iam/public-access.md  # publishing a repository to Anonymous
curl -s https://skyr.foo/~docs/terraform.md          # Skyr/AWS and the other provider-backed modules
curl -s https://skyr.foo/~docs/scl/reference.md      # every documented module, one line each
```

Module signatures are two curls away: the reference index above lists every
`Std/*` and first-party `Skyr/*` module with a summary, and each module's own
markdown carries one `### <ExportName>` section per export — unqualified names,
types first, then functions and values — each with its signature, docs, and a
bullet per field. Modules generated from a Terraform provider's live schema
(`Skyr/AWS/*`, `HashiCorp/Random`) are not in the index; `~docs/terraform.md`
covers those, and their field names come from the provider's schema.

```sh
# the whole module
curl -s https://skyr.foo/~docs/scl/reference/Skyr/Container.md

# every export it has, in page order
curl -s https://skyr.foo/~docs/scl/reference/Skyr/Container.md | grep -n '^### '

# one export's whole section, ending at the next export's heading
curl -s https://skyr.foo/~docs/scl/reference/Skyr/Container.md | sed -n '/^### Pod$/,/^### /p'
```

A name that is both a type and a constructor — `Pod` the output record and
`Pod` the resource call — has a section apiece, so that last command prints
both. Sections run long, so prefer the range form over `grep -A <n>`, which
cuts off mid-section.

Permissions are documented next to the operation that needs them: wherever a
page describes something IAM gates, it carries a `> *IAM*:` line naming the
verb and what it allows. Grepping the raw markdown for that marker answers
"what must I be allowed to do here":

```sh
curl -s https://skyr.foo/~docs/secrets.md | grep '> \*IAM\*:'
curl -s https://skyr.foo/~docs/scl/reference/Skyr/Container.md | grep '> \*IAM\*:'
```

Every verb the documentation describes is also collected, with a link back to
the page describing it, in the searchable index at
`https://skyr.foo/~docs/iam/verbs/` (a rendered page, not raw markdown).
