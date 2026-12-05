# pinnace

## 0.20.0

### Minor Changes

- 8e9f7bc: The `pinnace` bin loads the current directory's `.env` files with ldenv 0.10 (was 0.3), so a `.env` can name more files in `LDENV_EXTRA_FILES` and a `${VAR}` reference to one of their values expands to it instead of an empty string. Breaking for an env file written for ldenv 0.3: `ENV_EXTRA_FILES` is refused (renamed `LDENV_EXTRA_FILES`), so is `ENV_ROOT_FOLDER` (replaced by `LDENV_OVERRIDE_FOLDER` or `LDENV_BASE_FOLDER`), `MODE_ENV` and `.root.env` are no longer read, and a reference cycle between variables is an error; an env file ldenv refuses stops the bin with its message (`<file>: <reason>`), exit 1. An exported value still wins over every file.

## 0.19.0

### Minor Changes

- 11c6bf8: Two provisioning additions: an optional self-hosted PATH gateway per node, and a way to apply provisioning changes to a box that is already running.

  **`provision --gateway-domain <d>`** exposes the node's own Kubo gateway at `https://<d>/ipfs/<cid>/` and `/ipns/<name>/`, so you can view your sites on your own box instead of through a third party. Caddy gets a third vhost that forwards ONLY `/ipfs/*` and `/ipns/*` to the localhost gateway (anything else is a 404 at Caddy, which also keeps Kubo's routing API on that port private), and Kubo runs with `Gateway.NoFetch=true`, so the gateway serves only content the node already holds and can never act as an open proxy for arbitrary CIDs. `GATEWAY_DOMAIN` is written to the box env file and the on-box dashboard gains an `own gateway` field per site linking the cid and the ipns name through it. The `gateway` health indicator is unchanged and keeps probing a PUBLIC gateway. The hostname must be a bare hostname distinct from the API and dashboard domains (refused otherwise), so hosted site JavaScript can never share an origin with the status page. Without the flag the emitted cloud-init is byte-identical to before.

  **`provision --in-place`** prints a root bash script instead of the cloud-init. cloud-init only runs at first boot, so until now a changed input could only reach a box by recreating it. The script rewrites the same files the cloud-init writes (both are now rendered from one definition, so they cannot drift), then re-applies the Kubo setup with the daemon briefly stopped (a trap always restarts it), rewrites the Caddyfile, reinstalls the pinned agent and re-enables the timers. Pins, MFS sites, keys, the firewall and packages are untouched. `PINNACE_DRY_RUN=1` previews the env diff (bearer token masked) and the changed files, and it refuses to change `NODE_ROLE` or `RPC_BEARER_TOKEN` unless `PINNACE_ALLOW_ROLE_CHANGE=1` / `PINNACE_ALLOW_TOKEN_CHANGE=1` is set.

  The Kubo install step no longer depends on one download host: it skips the download when the pinned version is already installed (so an in-place reprovision never re-fetches it), and otherwise tries dist.ipfs.tech then the GitHub release, each with a bounded timeout. A live reprovision hit a dist.ipfs.tech outage that hung the old single `curl` for five minutes.

  Library: `ProvisionInput.gatewayDomain`, `ProvisionResult.reprovisionScript`, `NodeCommandContext.gatewayDomain` and `RenderStatusHtmlOptions.gatewayDomain` are new. `ProvisionResult` gaining a required field is a type-level change for anyone who constructs one (e.g. a test double for `provision`).

## 0.18.0

### Minor Changes

- 125026c: Add `pinnace set <id>` — change a live site's metadata (mode, ensName, keep) without rebuilding or re-placing its content

  A site already deployed in `ipfs` mode can now be promoted to `ipns` (or get an `ensName`, or a retention policy) in one command, using the content CID the nodes already hold:

  ```sh
  pinnace set --set-mode ipns --set-ens-name mysite.eth mysite
  ```

  It reads the site's current content CID from MFS, writes the resolved `metadata.json`, applies the site's `keep` policy, and in `ipns` mode publishes the IPNS record pointing at that existing CID. No CAR is built and no content is imported or re-placed. The same mode/ensName/keep flags as `deploy` and `pin` apply, resolved the same way (stated > stored > default; omitting preserves).

  Because it places no content, it is stricter than `deploy` about what it will infer: it REFUSES when the publisher does not hold the site, rather than resolving a preserved `mode` to the `ipfs` default and writing that demotion to the nodes that do hold it. It also reports the publisher's CID (the one the name resolves to) and names any node holding a different build, since `set` cannot fix that.

  Also adds `readSiteContentCidForWrite` / `SiteContentUnreadableError` to the library surface: the content-side twin of the existing strict metadata read, so a node that will not answer is never reported as a node that does not have the site.

## 0.17.0

### Minor Changes

- 26a79a6: Dashboard: copy-to-clipboard buttons on opaque identifiers + ENS field grouping.

  - Each opaque identifier (content CID, IPNS) now has a one-tap **copy** button beside it. The page gains a tiny progressive-enhancement `<script>` (the only client-side JS); without JS the values stay fully visible, selectable, and linked — nothing is lost.
  - The four ENS-specific fields (`ens name`, `eth.limo`, `origin`, `freshness`) are now grouped under a small **ENS** subheading, separate from the core fields (`content cid`, `ipns`, `sequence`, `mode`, `announced`, `gateway`).
  - The ENS group is shown **only** when the site resolves an ENS name to warm (`ensNameToWarm`). A site that opts out, resolves no name, or comes from a report path that does no resolving shows no ENS group — the four fields are all not-applicable, so showing them was noise without signal.

## 0.16.0

### Minor Changes

- 5bfa2f7: Redesign the `node status` dashboard as centered per-site cards with full, readable identifiers.

  The old page was one eleven-column table: the long nowrap cells pushed it past its centered column (so it read as off-centre), and the opaque `cid`/`ipns` identifiers had to be middle-elided to fit their cramped cells — hard to read and to compare across nodes. Each site is now a card on its own, so:

  - the page is centered and never overflows its column;
  - every opaque id (`cid`, `ipns`, the node `peerId`, and the `origin`/`freshness` paths) gets its own line at the card's full width and is shown in **full** (no elision), as an inverted-background badge that folds with `overflow-wrap: anywhere` instead of shredding into a one-character-per-line ribbon;
  - a light/dark color scheme keeps the inverted id badge legible in both modes.

  The full values still survive in the link `href`/`title` and in `status.json`, so showing them loses nothing. The honesty rules are unchanged: a check that could not run still renders the neutral `unknown (<reason>)`, never the red negative, and an absent verdict still reads `none`.

- a112f31: Print the publish recipe in the CI summary: `promote-to` / `install-ci --promote-to <id>`.

  An `ipfs`-mode staging pipeline ends with two steps no tool can take for you: promote the build to the live site, then move the ENS contenthash. They are easy to get wrong a week later, and the job summary is exactly where someone is already looking, so it now spells them out with the ids and the cid filled in:

  > This is a **staging** build: `mandalas.eth` still serves whatever it served before.
  > To publish it, in this order:
  >
  > ```sh
  > pnpm pinnace pin --from-site mandalas-staging --as mandalas.eth --endpoint https://ipfs-publisher.example.com
  > ```
  >
  > 2. set the ENS contenthash of `mandalas.eth` to `ipfs://bafy...`

  The composite action gains a `promote-to` input and `install-ci` a `--promote-to <id>` flag that bakes it in. It changes no behaviour, only the summary. The order is stated too, because it matters: promoting first means the node is already serving and warming that cid when the record moves, and the previous build stays pinned throughout, so nothing goes dark in between.

  Refused up-front: `--promote-to` with `--set-mode ipns` (an ipns deploy re-signs its own name, so there is nothing to promote), and a promotion target equal to the site being deployed.

## 0.15.0

### Minor Changes

- c5576d9: Add `pin --from-site <id>`: promote a staging site's current build to the live site.

  A site wrapper means "the cid this name resolves to". In `ipfs` mode, where every build has its own address and the ENS record only moves when a human moves it, a pipeline that deploys straight to the LIVE id therefore breaks that meaning on every push: the box warms a cid nobody resolves, `status` reports `freshness=stale` for ever, and the cid the record actually points at becomes UNTRACKED, which would let any future retention policy reclaim the live build.

  The fix is a third pin source. CI deploys to a staging id, and a human promotes when they are happy:

  ```sh
  pinnace deploy ./web/build mandalas-staging                   # CI, every push
  pinnace pin --from-site mandalas-staging --as mandalas.eth    # you, when ready
  ```

  - The source cid is read from MFS on ONE node and that single cid is fanned out, so an unevenly-landed deploy can never promote two different builds to two boxes. The publisher is read first (its view is the authoritative one, since it is the node that signs names), with the other targets as a reachability fallback so a down publisher cannot block a promotion. The node that answered is reported.
  - The destination keeps its OWN metadata: an omitted `--set-mode` / `--set-ens-name` preserves what the DESTINATION stores, never what the source stores, so promoting a plain `ipfs` staging build into a published `ipns` site keeps signing its name.
  - Promoting a site onto itself is refused (a no-op dressed as a promotion, and usually a typo for the other id), as is giving more than one source: the `cid` / `--from-ipns` / `--from-site` choice is now enumerated rather than checked pairwise, so a future fourth source cannot create an unchecked combination.
  - Rollback falls out for free: `pinnace pin <old-cid> --as <id>` with a cid you already know.

  `readSiteContentCid` is exported from the site-management module as the seam this reads through.

- 64f4255: Remember superseded builds, and add opt-in retention: `--set-keep <n>` and a `prune` verb.

  `deploy` and `pin` replaced a site's content and pinned the new root, but never accounted for the old one. Every re-deploy left an ORPHAN pin: content the node keeps for ever, that no site references, that `status` cannot see, and that no pinnace verb could reclaim (the only handle left was a raw Kubo `pin/rm`). In `ipfs` mode that is one orphan per push.

  The fix is deliberately two halves, with different defaults:

  - REMEMBERING is automatic. A write that changes a site's content records the superseded cid in that site's own `metadata.json` (`history`, most recent first), which is what makes it accountable at all, and makes rollback a normal command: `pinnace pin <old-cid> --as <id>`.
  - FORGETTING is opt-in, per site: `--set-keep <n>` / `--unset-keep` on `deploy` and `pin`, stored in the metadata and PRESERVED when omitted, exactly like `--set-mode` and `--set-ens-name`. An absent policy means KEEP EVERYTHING, because pinnace cannot read an ENS record: it knows what a gateway served, never what a contenthash says, so it can never prove an old cid is unreferenced, and a default retention would eventually unpin a live site.

  The new `pinnace prune <id> [--keep <n>] [--apply] [--host <name>]` applies a policy on its own, across every node. It is a DRY RUN until `--apply`, and the dry run performs every read and every check, so its report is what a real run would do rather than an estimate. A site with no stored policy and no `--keep` is refused, not guessed.

  Two invariants hold on every path:

  - Nothing is unpinned that another site currently resolves to. A Kubo recursive pin is not reference-counted, and sites SHARE cids routinely (promoting a staging build with `pin --from-site` leaves two sites on one cid; a rollback re-points a site at a cid still in its own history), so the guard reads every site's current content before unpinning anything, and refuses outright if it cannot list them. A cid skipped this way is reported and stays listed, because it is still held.
  - A cid leaves the history only once it has actually been unpinned, so a failed unpin is retried by the next prune instead of being forgotten while still occupying disk.

  Unpinning only makes blocks eligible for collection; the space comes back on Kubo's own `repo gc`, which pinnace still never triggers on your behalf. The verb says so rather than leaving you wondering why the disk did not move.

  Two behaviour changes worth knowing about, both in the write path: a placement now reads the site's current content cid first (that is the superseded cid), and a fully-stated write (`--set-mode` plus `--set-ens-name`/`--unset-ens-name`) now also makes ONE tolerant metadata read to carry `keep`/`history` forward. That read cannot refuse a write: neither field is an addressing decision, and losing `keep` fails safe (back to keeping everything), so the existing "a fully-stated write gets past a node whose MFS cannot be read" property is preserved.

## 0.14.0

### Minor Changes

- 39f7c89: Make `install-ci` emit a pipeline that actually deploys: nodes as args, a shared composite action, and `deploy --json`.

  The generated GitHub workflow could not run. Its deploy step set `IPFS_API`, `IPFS_TOKEN`, `SITE_NAME` and `SITE_MODE` and then called `pinnace deploy`, which reads none of the first three: hosts come from `--endpoint` / `pinnace.json` / `PINNACE_HOST_<NAME>_ENDPOINT` and tokens from `PINNACE_HOST_<NAME>_TOKEN`. Every emitted pipeline would have died on its first run with "no hosts", and `$SITE_NAME` expanded empty so the site-id positional vanished too. Its job summary read `steps.deploy.outputs.cid`, which nothing wrote. It stayed invisible because the emitter is pure and snapshot-tested as a string, so the snapshot only ever compared to itself: see `work/notes/findings/install-ci-emits-a-workflow-the-cli-cannot-execute.md`.

  - INFRASTRUCTURE IS ARGS, NOT ENV. The emitted step bakes your nodes in as literal `--endpoint` / `--replica-endpoint` args and the site as a literal positional, so the only repo secrets are the bearer tokens, named by the CLI's ordinary `PINNACE_HOST_<NAME>_TOKEN` rule. There is no CI-only env contract: a generated pipeline speaks exactly the surface you speak at your own shell. Emitting with no `--endpoint` defers to a committed `pinnace.json` and says so.
  - NEW GLOBAL FLAG `--replica-endpoint <url>` (repeatable, publisher-first, only alongside `--endpoint`), so a whole multi-node setup is expressible with args and no config file. Replicas are numbered `replica-1`, `replica-2`, ... in the order given, which is what names their env-only tokens. This is what makes args-only CI safe: content redundancy comes from the deploy/pin fan-out, and a replica's `mirror` timer replicates the signed record and never the content, so a node a run leaves out keeps serving the previous CID. A bare flag, a duplicated replica url, or replicas with no publisher are loud refusals.
  - NEW COMPOSITE ACTION `wighawag/pinnace/actions/deploy`, which both emit targets `uses:`. It owns the `pinnace deploy --json` call, the step outputs (`cid`, `ipns`, `mode`, `contenthash`, `url`) and the job summary, so generated YAML cannot drift from the CLI behind it. For an `ipfs`-mode site the summary prints the `ipfs://<cid>` to point ENS at, because each build has its own address.
  - NEW `pinnace deploy --json`: one machine-readable object (`cid`, `mode`, `ipns`, and the per-node `ok`/`failed` breakdown) instead of the human lines. A partial deploy is data, not just a stderr line, and the exit code is unchanged.
  - `install-ci` DOES NOT OWN YOUR BUILD. `--emit steps` renders the deploy step alone, to paste into a workflow that already builds however that repo builds. The default whole-workflow target takes `--package-manager npm|pnpm|yarn` (driving install + cache, with `pnpm/action-setup` before `setup-node`) and `--build-command`, instead of a hardcoded `npm ci`. The output directory stays stated via `--output-dir`, never auto-detected.
  - `install-ci` now installs when asked: `--write` writes the workflow and refuses to overwrite an existing one without `--force`. It still prints by default.

  BREAKING for anyone who generated a workflow with the old flags: `install-ci` now requires `--site <id>`, and `--build-command` is optional (and refused with `--emit steps`). Since the old output could not deploy, no working pipeline can regress.

  The emitter is now tested against its real counterparties rather than a golden string: the emitted YAML is parsed, every action input it passes is checked against the composite action's declared inputs, the token variables are checked against `config-resolution`'s own naming rule, and an acceptance test feeds the emitted argv to the real CLI dispatch against mock Kubo nodes with only the secrets the report asks for.

### Patch Changes

- 4a77748: Document `pin` in the README: mirroring an external CID, and the `--from-ipns` migration that had no docs at all.

  `pinnace pin` is half the product (it is what makes the boxes a pinning service for content you did not build, not only a deploy target), and `--from-ipns` is the one-command migration of an existing IPNS name onto your own nodes. Neither had a walkthrough. `--from-ipns` was not even in the command table's `pin` row: its only appearance in the whole README was incidental, inside an error-message example illustrating flag strictness, so an operator holding a CID or an old publisher's name could not find out from the docs that the verb they needed exists.

  - A new "Mirror content you did not build: `pin`" section in the package README: mirroring a CID across every node, `--host` / `--no-recursive`, `--set-mode ipns` for your own stable name over someone else's content, and `site remove` to stop.
  - A "Migrating from an existing IPNS name" sub-section: `--from-ipns` with the ENS-migration example, the accepted source forms (`k51...`, `/ipns/<id>`, `ipns://<id>`, DNSLink), the exactly-one-source rule, and the two deliberate non-features (you get YOUR name, not the source's key; a snapshot, not a follow).
  - A "What can go wrong" sub-section: retrievability, the blocking `pin/add`, the `pin`/`place`/`publish` stage tags, some-nodes-pinned being a success, the up-front `ipns`-mode refusals, and `pin` versus `site add`.
  - The command table's `pin` row now carries the `--from-ipns` source form, and the root README's pitch names the mirroring capability instead of reading as deploy-only.

  Documentation only: no behaviour, flags or output changed.

## 0.13.1

### Patch Changes

- 9938995: Fix the IPNS record export: `routing/get` was returning Kubo's JSON envelope, not the record, which broke replica re-announce.

  Kubo's HTTP RPC does not return raw record bytes for `routing/get`. It returns a JSON `QueryEvent` with the record base64-encoded in `Extra`; the raw bytes a `ipfs routing get > file` redirect produces come only from the CLI's text encoder. `KuboRpcClient.routingGet` was reading the body as bytes, so it handed back the envelope.

  That envelope is a 200-OK, non-empty, text body, so nothing upstream failed on it. The publisher wrote it to `/records/<id>.ipns-record`, replicas fetched it and `routing/put` it, and `routing/put` validates IPNS records, so the replica re-announce (the grace window the whole publisher/replica model exists for) could not work. It surfaced only once `status` started parsing records for the sequence number, as `record is malformed / proto: cannot parse invalid wire-format data`.

  - `routingGet` now parses the envelope and base64-decodes `Extra`, and REFUSES loudly (naming the node) when the body is not JSON or carries no `Extra`, rather than returning an empty record that would later read as "this name has no record".
  - The signed record is now BYTES end to end. `PublisherFetch` returns `Uint8Array`, the production fetch uses `arrayBuffer()`, and the replica cache is read and written as binary. A record is arbitrary protobuf, so any string round trip applies UTF-8 and corrupts it. Only the `.ipns-name` sidecar stays text.
  - The test mock gained `routingGetBody()`, so the real wire shape is written down once. The old tests seeded `routing/get` with raw bytes, encoding a contract Kubo does not honour, which is why this reached production.

  Exported records and cached records on existing boxes are rewritten in the correct form on the next `republish`/`mirror` timer tick.

  Also makes the dashboard readable: long CIDs and IPNS ids are middle-elided for display (`bafybeigbx…mdakey`) with the full value in the link's `href` and `title`, long `unknown` reasons are truncated with the full text in a tooltip, and `word-break: break-all` is gone. At eleven columns a 59-character CIDv1 was being shredded into a one-character-per-line ribbon.

## 0.13.0

### Minor Changes

- cd72f21: Surface the IPNS record SEQUENCE, the number that decides which record wins, and document the failover procedure it belongs to.

  Among unexpired IPNS records the highest sequence wins, and pinnace reported it nowhere. That mattered most in the one situation the publisher/replica model exists for: when a NEW box starts signing a name that is already live, Kubo looks for the existing record locally and then in the routing system, and if both miss (likely on a box that booted minutes ago) it cannot tell that apart from a genuinely new name and silently starts at sequence 0. That record loses to the dead publisher's for the rest of its ~72h validity while every indicator reads green.

  - `status` now reports `seq` per site, on the CLI line, in `status.json` and as a dashboard column. It is three-valued: the number when read, `unknown (<reason>)` when the record could not be read, and absent when the node holds no key for the site. It is never a fallback `0`, because a spurious `0` is precisely the failure it exists to expose. Comparing `seq` across hosts is how a half-completed failover, or two boxes signing one name, becomes visible.
  - `KuboRpcClient.namePublish` accepts an explicit `sequence`, the corrective lever (Kubo refuses anything not strictly higher than the current record, so it cannot silently regress a name). Deliberately not exposed as a CLI flag.
  - New `KuboRpcClient.nameInspect` decodes a raw signed record via Kubo's `name/inspect`; pinnace decodes no protobuf itself.
  - New failover runbook at `docs/failover.md`, and the README no longer implies that recovering a name means reprovisioning boxes: a replica's `PUBLISHER_ENDPOINT` is a URL against the publisher's dashboard vhost, so repointing one DNS record moves every replica to a new publisher with no SSH and nothing to reprovision.

## 0.12.0

### Minor Changes

- f75279a: `status` can now say "your ENS name is not pointing at this site" and "eth.limo is serving an older CID".

  Until now the eth.limo column answered one question: does `<name>.limo` respond? A live box answered YES, with every other indicator green, while eth.limo was resolving through a DIFFERENT publisher's name — the operator had pinned the content with `pin --from-ipns` and never repointed the ENS contenthash, so pinnace was refreshing an ORPHANED name nothing referenced and the site was one old-publisher outage away from going dark.

  Each site now reports TWO INDEPENDENT axes, read from the `x-ipfs-path` / `x-ipfs-roots` headers of the probe that already ran (no second request, no second seam), in the CLI `status` line, the `status.json` payload and the dashboard:

  - `ethLimoOrigin`: `ours` (the path names this site's IPNS id, or its CID for an `ipfs`-mode site), `foreign (<path>)` NAMING the other name/cid it points at instead, `frozen (<path>)` (an `ipns`-mode site whose ENS holds an immutable `/ipfs/<cid>`: correct today, but it will never follow a future deploy), `unknown (<reason>)`, or `n/a` for a site that resolves no ENS name.
  - `ethLimoFreshness`: `current`, `stale (<served cid>)`, `unknown (<reason>)`, or `n/a`.

  They are never collapsed into one verdict — the regression above is precisely a `foreign` origin serving a `current` cid. `stale` and `frozen` render as neutral ATTENTION states, never the red negative: a gateway lagging a fresh deploy is normal IPNS propagation, not a fault. A missing header or a probe that could not be made reports `unknown` WITH its reason on both axes, never a confident negative, and a site with no ENS name reports `n/a` (nothing to ask), which stays distinct from `unknown` (could not ask).

  HONESTY, stated in the code docs, the README, the dashboard footer and the glossary: these axes observe what eth.limo RESOLVED AND SERVED through its own cache. They are NOT a read of the ENS record (pinnace speaks no Ethereum RPC — wiring a name into ENS is the consumer's job), so they can lag reality and cannot tell a wrong contenthash from a stale gateway cache.

  BREAKING for library consumers who inject their own gateway probe: `GatewayProbe` now resolves to `{status, headers?}` instead of a bare status number, so the ONE probe seam carries the headers these axes need rather than a second probe type being introduced. `defaultGatewayProbe` and every CID-gateway behaviour are otherwise unchanged.

  ## Decisions

  Full rationale (alternatives considered, what each touches): `work/notes/observations/ethlimo-origin-and-freshness-decisions.md`.

  - **The probe seam was WIDENED once** to a result object rather than forked into a header-reading probe beside it, and rather than returning a `number | object` union that would leave one seam with two shapes. Touches every injector of `GatewayProbe`.
  - **This is a `minor`, not a `patch`**, answering the open review question about the previous widening of this same exported type: a change to an exported type's shape is a minor, even pre-1.0.
  - **`frozen` applies to ANY `/ipfs/<cid>` under a name-publishing site**, whether or not that cid is current: `origin` judges what the record POINTS AT, and `freshness` answers separately whether it is ours. Folding the cid comparison into the origin axis is the collapsing the two axes exist to avoid.
  - **`foreign` is the only new state painted as a negative.** For an `ipfs`-mode site it may be an older cid of your own; from outside there is no way to tell that from another site's cid, and the docs say so.
  - **Cids are compared as strings**, so a different encoding of the same cid reads as `stale` — one more reason `stale` is an attention state, not an accusation.
  - **The `ok`/`unverified` roll-up token is unchanged**: a mismatch does not flip it, so a consumer alerting on it must read the two new fields.

## 0.11.0

### Minor Changes

- 2425cd7: Give the package ONE version source of truth, and make the cloud-init agent pin derive from it.

  `pinnace version` now prints the package's real version, BARE (`0.10.0`), so `$(pinnace version)` is directly usable in a script. It used to print the package NAME (`pinnace`), unfinished scaffolding, so anyone parsing the old output sees a change (both READMEs and the emitted `pinnace-setup.sh` use it only as a post-install smoke test, which is unaffected).

  The cloud-init agent pin (`PINNACE_VERSION` in `/etc/pinnace-node.env`, i.e. what a box runs `npm install -g pinnace@<...>` on) is no longer a hand-typed literal: it defaults to the version of the CLI that GENERATED the cloud-init. A box therefore installs the agent matching its generator by construction. The old literal had to be predicted and edited before merging each Version PR, and drifted when that was missed: `0.10.0` shipped correctly, but `0.8.0` shipped pinning `0.7.0`, so a box provisioned from it installed the pre-correction agent. The pin's contract is unchanged in substance: still an EXACT version (never floating `latest`), and a given build always emits the same pin; `--pinnace-version` / `ProvisionInput.pinnaceVersion` still overrides per box.

  Both consumers read one module, `PINNACE_VERSION` (exported from the package root), which resolves the version from the package's own `package.json` at runtime, relative to its own module URL, which is correct in the dev/test path and in the built `dist` a global `npm install -g pinnace` runs on a box (proven by building and running the real `dist` bin in the tests, and by installing a packed tarball into a throwaway global prefix). A missing or version-less `package.json` fails loudly rather than reporting a placeholder version.

  ## Decisions

  Full rationale (alternatives considered, what each touches): `work/notes/observations/derive-version-from-package-decisions.md`; the observation it closes is `work/notes/observations/cloud-init-version-pin-trails-the-release.md`.

  - **`version` prints BARE, not `pinnace <version>`.** The old output was the package name, so there was no contract to preserve; bare avoids forcing every consumer to cut a field. Touches: the two READMEs' smoke test and the emitted `pinnace-setup.sh` (neither breaks).
  - **DERIVE the pin (option 1 of the observation) rather than enforce the literal in CI (option 2).** Removes the failure class instead of policing it, at the cost that the agent version is chosen by the build rather than per release by a human. `DEFAULT_KUBO_VERSION` stays a literal on purpose: Kubo is an external dependency a human chooses; the agent is our own code. Touches: `--pinnace-version` (now the only way to pin a different agent) and the release ritual (the "bump the pin" step is gone).
  - **Provision tests inject a fixed FAKE pin (`9.9.9`); the default is asserted by comparison against `PINNACE_VERSION`, never a literal.** Otherwise every changesets bump would redden the snapshot on main, trading a once-per-release manual edit for a once-per-release build break. Verified by running the suite green with `package.json` temporarily set to `99.1.2`.

## 0.10.0

### Minor Changes

- 4632251: Pin the cloud-init agent version to `0.10.0`, the version this release publishes.

  The headline change is that `status`'s three external checks (`announced`, the CID-gateway probe, the eth.limo probe) are now three-valued rather than boolean, which changes the reported shape: a check that could not RUN reports `unknown` with its reason instead of a confident negative. A live box reported `announced=false` for a site the delegated router was listing correctly at that moment; the lookup had failed on the client and a failed lookup was indistinguishable from a real negative.

- a8da8bd: Stop `status` reporting a failed check as a confident negative. A live box reported `announced=false` for a site the delegated router was, at that moment, listing correctly: the providers lookup had failed (`if (!res.ok) return {Providers: []}` flattened a rate-limit 429 into an empty provider list), and a failed lookup was indistinguishable from a real negative. The two gateway probes had the same shape — a probe that could not be MADE was recorded exactly like a gateway that answered and did not serve.

  All THREE external checks (`announced`, the CID-gateway probe, the eth.limo probe) are now three-valued: `yes` / `no` / `unknown` WITH the reason (`http 429`, `fetch failed`, `no peer id`). Only a check that ANSWERED reports a negative; a non-2xx from the routing endpoint, a thrown network/DNS/parse error, and an unidentifiable node all report `unknown`. A gateway that ANSWERS a non-2xx is still a real `no` (it told us it does not serve); only an unmakeable probe is `unknown`. The eth.limo column keeps its NOT-APPLICABLE state (a site that resolves no ENS name) DISTINCT from `unknown`: "nothing to check" and "could not check" are different answers.

  Surfaces: the CLI line prints `announced=unknown (http 429)` (a check that ran keeps its `true`/`false` tokens, and `n/a` still means no eth.limo name); the dashboard renders unknown as a NEUTRAL `unknown (<reason>)` instead of the red cross, and a check the report did not run at all reads `unknown` too rather than `no`; the per-site `ok`/`unverified` roll-up treats unknown as `unverified` (never `ok`, never a failure).

  Breaking for direct consumers of the report shape: `SiteStatus`/`SiteOutcome`/`StatusPageSite` `announced`, `gatewayServes` and `ethLimoServes` — and the `status.json` payload keys of the same names — carry `{state: 'yes' | 'no' | 'unknown', reason?}` instead of a boolean (new `CheckOutcome` vocabulary, exported with `checkAnswer`/`checkUnknown`/`isYes`/`checkState`/`CheckUnavailableError`). `gatewayHttp`/`ethLimoHttp` are unchanged. The error policy is unchanged: no check throws, and `status` still renders fully when every external call fails.

## 0.9.0

### Minor Changes

- f30ee4c: Release as a MINOR: an unknown flag is now a REFUSAL, which changes behaviour for any script passing a stale flag.

  - **Unknown flag names are rejected.** Previously `parseArgs` accepted any `--token` and stored it, so a flag no verb reads was silently ignored. Running `pin ... --mode ipns` after the `--set-mode` rename parsed cleanly, published no IPNS record, and stored `mode: ipfs`, which would have made `republish` skip the name until it lapsed. Each verb now declares its flags, an unknown one is a loud error listing the accepted set, and renamed flags get a hint (`--mode` suggests `--set-mode`).
  - **eth.limo warming is visible and honest.** `status` and the dashboard now PROBE the resolved `https://<name>.limo/` and report whether it serves, instead of only naming it; and `warm` no longer reports `warmed` for a site whose every fetch failed.
  - **An inferred `ensName` no longer displays as `none`/`unset`.** A `.eth` site with no stored name showed "none" beside a working eth.limo link; it now shows the inferred name marked as inferred, in both the CLI and the dashboard.

  Also pins the cloud-init agent version to `0.9.0`, the version this release publishes.

### Patch Changes

- 94d6aab: Make eth.limo warming VISIBLE in `status` and HONEST in `warm`: an operator can now see whether `https://<name>.limo/` — the URL a human actually visits — works.

  `status` PROBES the eth.limo URL each site resolves, not just the CID gateway. Every site whose `ensName`/`.eth` id resolves a name (the same `resolveEnsNameToWarm` rule the on-box `warm` loop uses) gets `https://<name>.limo/` probed, and the result appears in all three places the other per-site fields already do: the CLI line (`eth.limo alice.eth.limo ethLimoServes=true`), the `status.json` payload (`ethLimoServes` + `ethLimoHttp`), and the dashboard's `eth.limo` column, which now shows the name AND an ok/no verdict instead of only a name. A site that resolves NO name (an `ensName: ""` opt-out, or a non-`.eth` id with no explicit name) has nothing to probe and reads as NOT APPLICABLE — absent in the payload, `n/a` on the CLI line, no verdict on the dashboard — never as a failure. The `announced` and `gateway` columns are unchanged, as is the `ok`/`unverified` token, which stays about the CID. A probe failure is reported, never thrown: `status` keeps working when eth.limo is down.

  `warm` stops claiming success it does not have. `pinnace node warm` reported `warmed` for every site regardless of what happened — a site whose every fetch failed still reported `warmed`. It now records what actually occurred, per site: `warmed` (every attempt succeeded), `partly-warmed` (some did not — typically the CID gateways are hot but `<name>.limo` is not, the interesting case for a `.eth` site), `warm-failed` (all failed), or `nothing-to-warm` (nothing was attempted: no gateways configured and no ENS name). `ethLimoWarmed` on the per-site outcome says which half failed. A cold gateway that ANSWERS (504/404) counts as a failed warm, exactly like one that throws. The load-bearing error policy is unchanged: warming failures are RECORDED, never raised, so a cold or broken gateway still never fails the verb.

  Library note: the injectable `GatewayProbe` was WIDENED from `(cid) => Promise<number>` to `(url) => Promise<number>` so one probe seam covers both probed URLs rather than forking a second one; the CID's gateway URL is now built by the status core (`cidGatewayUrl`), and `<name>.limo` has a single spelling (`ethLimoUrl`, beside the rule that resolves the name). Anyone injecting a custom `gatewayProbe` receives a full URL instead of a bare cid.

- c4819d8: Refuse an unknown CLI flag instead of ignoring it: the rule "a flag you type must never mean nothing" now covers a flag's NAME, not just its value.

  BEHAVIOUR CHANGE. Every verb declares the flags it accepts, and anything else is a loud error naming the offending flag, listing what that verb does accept, and exiting non-zero WITHOUT performing the operation. Anyone whose scripts pass a stale or misspelled flag will now see a refusal where the flag was previously parsed and silently dropped. That silence was a real, shipped failure: after the `--mode` -> `--set-mode` rename, `pinnace pin --from-ipns <src> --as ronan.eth --mode ipns` parsed, was read by nobody, pinned the site as `ipfs` with no IPNS record published, and stored `mode: ipfs`, which would have made the on-box `republish` skip the name until it lapsed. It was caught only because a human noticed a missing `ipns://` line; a CI or cron run would have failed silently. The same now catches plain typos (`--set-mod ipns`).

  `--mode` gets an explicit RENAME HINT: on `deploy` and `pin` it refuses with "`--mode` was RENAMED: did you mean `--set-mode`?". The hint comes from a small static map of this project's renamed flags, and is only offered when the replacement is a flag that verb actually accepts.

  Nothing valid is refused: the accepted set was enumerated per verb from the code (`provision`, `deploy`, `pin`, `status`, `derive`, `install-ci`, `site`, `authorize`, `node`, `version`), the PREFIX-shaped `--host-endpoint.<name>` / `--host-token.<name>` stay accepted on every node-touching verb (matched by prefix, for any host name), and the globals `--config` / `--endpoint` are stripped before the check so they are never reported as unknown from either side of the command. `authorize` keeps its own tailored `--host` refusal. Three verb surfaces tighten as a consequence: `deploy --host` (a deploy fans out to every node by design), and any flag on `node <verb>` or `version`, are now refusals rather than silent no-ops.

  The bare-flag refusal is unchanged and composes with this one: the name check runs first, so a bare UNKNOWN flag now reports "unknown flag" rather than "needs a value", while a bare KNOWN flag still says "needs a value". `parseArgs` itself is untouched and no arg-parsing dependency was added.

- b9fe50f: Stop telling an operator a site has NO ENS name when it demonstrably has an inferred one.

  Both status renderers described the STORED `ensName` field, but the column is READ as "what is this site's ENS name?". For a `.eth` site that stores none, those two answers differ, so the row contradicted itself: the CLI printed `ronan.eth: ... ensName unset eth.limo ronan.eth.limo`, and the dashboard showed a grey `none` in the `ens name` cell beside a ticked `ronan.eth.limo` link in the next one.

  The `ens name` column now shows FOUR states instead of three, using the `ensNameToWarm` the report had ALREADY resolved: a STORED name prints as itself; an ABSENT name that resolved anyway prints as the name it warms, MARKED inferred (`ronan.eth (inferred)` on the CLI line, `ronan.eth` plus a muted `(inferred)` hint in the dashboard cell) so it stays distinguishable from a stored name that OVERRIDES the id; `""` still reads as `opted-out` / `opted out`; and a site with nothing stored and nothing resolved still reads as `unset` / `none`.

  Display only. Nothing about resolution, warming or storage moves: the three-valued stored field, `resolveEnsNameToWarm` and what the box warms are unchanged, and the `status.json` payload keeps carrying raw, unannotated `ensName`/`ensNameToWarm` (the annotation is presentation, so machine readers see exactly what they saw before). The dashboard renderer still resolves nothing itself — it renders the name the report resolved, and a `.eth` id the report did not resolve still reads as `none`.

## 0.8.1

### Patch Changes

- b8dfb5d: Pin the cloud-init agent version (`DEFAULT_PINNACE_VERSION`) to `0.8.1`, the version this release publishes, so a freshly provisioned box installs the agent that matches the CLI releasing it. The `0.8.0` release shipped with the pin still on `0.7.0`, so a box provisioned from it would have installed the pre-correction agent (no `authorize`, no metadata write-path guards, and a `republish` that ignores a site's stored `mode`).

## 0.8.0

### Minor Changes

- 3f7daf2: Release the post-reshape correction set as a MINOR, because two changes alter behaviour an existing setup can feel rather than merely repairing it.

  - **`promote` is replaced by `authorize`** (breaking rename, `--host` dropped): the verb now targets the config's declared publisher, is idempotent, and no longer pretends to change any role. Failover is a reprovision, and the docs now say so.
  - **`deploy --set-mode ipns` on a keyless publisher** no longer exits 0 having quietly signed nothing: it either imports the derived key (when the master is available) or refuses before writing to any node.
  - **`republish` honours a site's stored `mode`**, so a site stored as `ipfs` is no longer signed just because a key for its id happens to sit in the keystore.

  Together with the metadata write-path repairs and the `--endpoint` fixes, this is a behavioural release, not a patch.

### Patch Changes

- ffb0c64: `promote` is replaced by `authorize`: an honest verb that does exactly what it says.

  BREAKING: `pinnace promote <id> [--host <name>]` is GONE (a hard rename, no alias) and `pinnace authorize [<id>]` replaces it. `--host` is no longer accepted by this verb at all: the config already declares which host is `role: publisher`, so the flag could only restate or contradict it, and typing one is now a loud usage error rather than a silently ignored flag. From the package root, `promoteReplicaToPublisher` / `PromoteReplicaInput` / `PromoteReplicaResult` are replaced by `authorizePublisher` / `AuthorizeInput` / `AuthorizeResult` (plus `AuthorizeSecondSignerError`, `AuthorizedSite`, `AuthorizeStatus`, `AuthorizeHost`, `AuthorizePublisherTarget`), and the core moved from `publisher/record-sequence.ts` into its own `publisher/authorize.ts`.

  The FICTION is deleted. `promoteReplicaToPublisher` returned a hard-coded `role: 'publisher'` and its docs said it flipped the node's role, while persisting nothing: a node's role lives in `pinnace.json` `hosts[].role` and in the box's own `NODE_ROLE` (a cloud-init env value, unreachable over Kubo RPC), neither of which that call touched. Its `currentRole` input was declared and never read. Both are gone. The verb grants key MATERIAL and says so, and the result now reports what actually happened per site: the key name, its ipns id, and whether it was imported now (`authorized`) or was already there (`already-authorized`).

  What `authorize` is FOR is the master-free CI bootstrap: run it ONCE from the machine that holds `PINNACE_MASTER`, and CI deploys that name forever with no master in the pipeline. (`deploy` auto-imports the key too, but only when it HAS the master, which bootstraps nothing for a CI-only project.) It targets the config's declared publisher; the bare form covers every site the publisher holds in MFS, while `authorize <id>` covers exactly that site and does NOT require it to exist in MFS yet, so a key can be pre-authorized before the first deploy.

  It is now IDEMPOTENT: the publisher's keystore is probed with `key/list` FIRST, and a key already held is a clean no-op reported as `already-authorized`, never a re-import. Three refusals guard it, all before anything is written: a config declaring ZERO publishers (nothing to authorize) or MORE THAN ONE (exactly one node per IPNS name may sign it), and another configured host already holding a key for the site — importing then would create a SECOND signer, and two signers race the record's sequence numbers so the name flaps between their cids. The existing refusal to import onto a `replica` (`KeyImportRoleError`, ADR-0003) is unchanged and is now actually reachable: the target's DECLARED role is passed to the import seam instead of the hard-coded `'publisher'` the old code sent.

  `--endpoint <url>` still works and is documented as the ASSERTION it is: it MINTS a synthetic host named `publisher` with role `publisher`, so the operator is claiming that node is the publisher and pinnace cannot verify it (the box's real `NODE_ROLE` is not exposed over Kubo RPC). The role guards therefore cannot fire on that path, and with one visible node neither can the second-signer guard. Nothing fakes a check.

  The docs are corrected to match: the README command table + walkthrough and the CONTEXT.md glossary now describe `authorize`'s primary CI-bootstrap use, state plainly that a real FAILOVER is currently a REPROVISION of the box (roles and `PUBLISHER_ENDPOINT` are cloud-init values), and no longer describe this verb as changing any role. `deploy`'s key-missing refusal now names `pinnace authorize <id>` instead of `pinnace promote <id> --host <name>`.

- 9f5651c: `deploy` now honours a resolved `ipns` mode the way `pin` already does: it either produces a working name or fails telling you exactly how to fix it, and never anything in between.

  Previously a deploy asked for a name it could not sign exited 0 having landed the content: the publisher held no key for the site, the publish was silently skipped, and no `ipns://` line was printed. On a FIRST deploy that looked like a live name that did not exist; on a re-deploy of a site STORED as `ipns` (the mode is preserved, so this needs no flag) the content updated while the name kept pointing at the OLD cid, silently.

  `deploy --set-mode ipns` (and a preserved stored `ipns`) now carries pin's policy. The key already on the publisher publishes as before, needing NO master: that is the CI path and it is unchanged. A publisher holding no key gets the DERIVED key imported (`importIpnsKeyIntoPublisher`, the same seam `pin`/`promote` use, which refuses a replica), so a new `ipns` site no longer needs a separate `pinnace promote` step; `promote` is now documented as the deliberate failover / replica-promotion path it is. Nothing is ever generated on the box: no `key/gen`, and no auto-promotion of a replica.

  The two new refusals are PRE-FLIGHT, before the CAR is built and before any import, pin, MFS placement or metadata write on ANY node, so a deploy that cannot honour its mode changes nothing anywhere: `DeployDerivedKeyRequiredError` (a signing target holds no key and no key material was derivable, naming all three remedies: export `PINNACE_MASTER`, run `pinnace promote <id> --host <name>`, or deploy with `--set-mode ipfs`) and `DeployPublisherRequiredError` (nothing in the fan-out can sign: no publisher, or every publisher has `publish` disabled). Both are refusals of the WHOLE run, not per-node failures; a node that merely fails to answer its keystore probe is still just that node's failure, and the rest of the fan-out proceeds.

  BEHAVIOUR CHANGE: `deploy --set-mode ipns` against a keyless publisher used to exit 0 without signing. It now either auto-imports the key (with `PINNACE_MASTER` set) or exits 1 having touched nothing. `--set-mode ipns` with every target unable to sign (previously a quiet land-only deploy) now also refuses. `ipfs` mode is completely unaffected: no keystore lookup, no master, no refusal. New from the package root: `DeployDerivedKeyRequiredError`, `DeployPublisherRequiredError`, and `DeployInput.derived` (the CLI derives it from the env-only master + the site `id`, exactly as `pin` does).

- e398445: Make `--endpoint` behave like the global, honest flag it reads as.

  It is now accepted on EITHER side of the command, exactly like `--config`: `pinnace --endpoint <url> status` and `pinnace status --endpoint <url>` are the same invocation (the leading form used to exit 1 with a misleading `unknown command '--endpoint'`). It is stripped globally before the verb parses anything, so nothing about what it MEANS changed: still the arg tier of the resolution (arg > env > file), still replacing the file's hosts for that run, with `--host-endpoint.<name>` still overriding the endpoint OF a configured host. Given more than once it is a loud usage error naming both values, rather than a silent pick.

  A BARE `--endpoint` is now refused. Previously it parsed as an empty value and was dropped, so `pinnace deploy --endpoint --set-mode ipns ./dist mysite` discarded the operator's targeting instruction and deployed to EVERY host in `pinnace.json`: the worst shape of failure, a narrowing instruction silently widened. All three bare shapes (end of the line, immediately followed by another `--flag`, an explicit empty value) now fail loud naming the flag and its form, in either position.

  The same swallowed-bare-form defect is fixed on every sibling flag, generalising the rule the bare `--set-mode` refusal established: a flag the operator typed must never mean nothing. Any value-taking flag written with no value is now a usage error naming it, so these no longer silently revert to the default they were meant to override: `--host` (a bare one widened a `pin` to every node, and let `site`/`promote` auto-pick), `--gateways`, `--host-endpoint.<name>`, `--host-token.<name>` (which used to override with `''`), `--from-ipns`, and the optional flags of `provision` (`--dashboard-domain`, `--publisher-endpoint`, `--kubo-version`, `--pinnace-version`, `--node-major`) and `install-ci` (`--branch`, `--node-version`). Two flags are deliberately exempt, keeping their existing meaning: `--set-ens-name` (bare = infer from a `.eth` id) and `--set-mode` (which owns a tailored refusal naming `ipfs|ipns`). The arg parser itself is unchanged.

- f3b715b: The on-box loop now ACTS on the per-site metadata it could already see: `republish` obeys the stored `mode`, and `status` reports it.

  `republish` used to decide whether to sign purely from keystore-key presence, so a site the operator deliberately stores as `mode: ipfs` was still signed and republished whenever a key happened to exist for its id (left over from an earlier ipns life, or derived for a sibling purpose). It now resolves per site: a stored `ipfs` is NEVER published, even with a key, and reports its own `ipfs-mode` outcome rather than `no-key` (which would claim a key was missing when one is present); a stored `ipns` behaves exactly as before (key -> `exported`, no key -> `no-key`); and a site with NO stored mode also behaves exactly as before, key presence deciding, so an existing live site placed before metadata existed keeps republishing.

  `status` reported nothing from the metadata, so an operator could not see what the box would do with a site. `SiteStatus` (and the `node status` payload, `status.json`, and the dashboard page) now carry the stored `mode`, the stored `ensName` and `ensNameToWarm` — the eth.limo name resolved by the same `resolveEnsNameToWarm` rule the on-box `warm` loop uses, never a second copy of it. The three-valued `ensName` stays three-valued end to end: `""` (opt out) is reported as `""` and never flattened to absent, absent leaves no key in the JSON at all, and the dashboard renders "opted out" and "none" differently. The dashboard table gains `mode`, `ens name` and a linked `eth.limo` column; `pinnace status` prints the same three per site.

- c49226d: Close the two paths through which a write could silently destroy a site's stored MFS metadata.

  `site add` now PRESERVES: it states neither `mode` nor `ensName`, and stating nothing is not a licence to overwrite, so it resolves its `metadata.json` through the same `resolveSiteMetadataToWrite` seam `deploy`/`pin` use. Re-adding an existing site keeps its stored `ensName` and its stored `mode` (it no longer demotes a published `ipns` site to `ipfs` and drops its eth.limo name); a FIRST add still records `{mode: 'ipfs'}` — the DEFAULT mode of a site that stores none, not a report of the placement it performed.

  On the WRITE path, "this site stores nothing" must now be established POSITIVELY, from a successful `files/ls` that does not list `metadata.json` (walking up to the sites dir, and to the MFS root, so a first deploy and a fresh box are still clean absences). Any other failure — the listing itself failing, or the file being listed but unreadable — is an OUTAGE, and the write is REFUSED with a loud `SiteMetadataUnreadableError` naming the site, the node and the failed step, writing nothing. Previously a down or 401ing node made a no-flag re-deploy/re-pin resolve to `ipfs`, overwrite the stored metadata and exit 0. Kubo's error text is never inspected; the shape of a successful listing is the signal. An operator can still write through an unreadable node by stating the whole record (`--set-mode` plus `--set-ens-name`/`--unset-ens-name`), which needs no read at all.

  The tolerant discovery read is unchanged: `discoverSites` (and the on-box `warm`/`republish`/`status` loop it feeds) still reads absent, malformed or unreadable metadata as empty and never fails the pass. New from the package root: `readSiteMetadataForWrite` and `SiteMetadataUnreadableError`; `KuboRpcClient.baseUrl` is now public so an error can name its node.

## 0.7.0

### Minor Changes

- b0e8c3f: `pinnace.json` is now INFRASTRUCTURE only (`hosts`, `gateways`) and OPTIONAL.

  - **The `sites` array is gone from the config schema** (`SiteConfig` is no longer exported). A site's identity and its per-site metadata (`mode`, `ensName`) live in the node's MFS wrapper `/sites/<id>/{content,metadata.json}`, written at deploy/pin time, so there is no site state in the config to keep in sync by hand. A stale `sites` key in an existing file is simply ignored, exactly as a stray `master`/`token` is.
  - **BREAKING: `--mode` is renamed `--set-mode`, on BOTH `deploy` and `pin`**, and a site's mode is now RESOLVED rather than restated every time: `--set-mode ipfs|ipns` > the mode STORED in the site's MFS `metadata.json` > `ipfs`. The old "mode from the matching `pinnace.json` site entry" fallback is REMOVED (there are no config sites), and the metadata takes its place as the durable home. OMITTING the flag now PRESERVES — exactly like omitting `--set-ens-name` — so `pinnace deploy ./dist mysite` on a published site still signs and refreshes its IPNS record instead of silently demoting it to `ipfs`; only a site that stores no mode at all (a first deploy/pin) runs as `ipfs`. There is no `--unset-mode` (an absent stored mode simply means `ipfs`); a BARE `--set-mode` is a loud usage error naming the two values, and any other value is the unresolved-mode refusal naming the site. For a multi-node fan-out the mode is resolved ONCE from the PUBLISHER (the node that holds the key and signs) and that one value is written to every node's metadata, so nodes cannot diverge. Update any script or workflow that passes `--mode` (the emitted GitHub workflow now passes `--set-mode "$SITE_MODE"`).
  - **`derive <id>` and `promote <id>` take the id from the argument verbatim** (there is no config entry to normalise it against); `derive` needs no config file at all.
  - **NEW `--endpoint <url>`**: supplies ONE publisher node directly on the command line, so `deploy`/`pin`/`status`/`site`/`promote` work with NO `pinnace.json`. Its bearer token stays env-only under the usual convention (`PINNACE_HOST_PUBLISHER_TOKEN`), and a missing one is the same loud, named error. Being the arg tier it replaces the file's hosts for that run (arg > env > file); `--host-endpoint.<name>` still overrides the endpoint OF a configured host.

  Precedence (arg > env > file), the env-only master + tokens, and the `--config <path>` behaviour (a named-but-missing file still fails loud) are unchanged.

- eb67a0e: `deploy` and `pin` now write the REAL per-site metadata into the MFS wrapper's `metadata.json`: the `mode` the operation ran in, plus the site's `ensName` (the eth.limo warming lever the on-box loop reads). Two verb-flags reach every state of that three-valued field, on `deploy` and on BOTH `pin` entry points (`pin <cid>` and `pin --from-ipns`):

  - `--set-ens-name <name>` sets `ensName` to that name (warm `<name>.limo`); the name and the site id do NOT have to be `.eth` (the ENS name is decoupled from the id).
  - `--set-ens-name` with NO value REMOVES the key, so the on-box rule INFERS the name from a `.eth` id. It fails loud when the id does not end in `.eth` (there would be nothing to infer). Bare = the flag at the end of the args or immediately followed by another `--flag`, the existing no-value convention.
  - `--unset-ens-name` persists `""`, the opt-out: never warm eth.limo, even for a `.eth` id.
  - OMITTING both LEAVES the site's `ensName` alone: a first deploy/pin leaves it ABSENT (a `.eth` id then warms by inference), and a re-deploy/re-pin PRESERVES the existing value — including a prior `""` opt-out — via a read-modify-write of the site's current `metadata.json` on each node. Omitting is never a delete, and never authors a name.

  The two flags are mutually exclusive (a usage error), and both refusals happen before any node is touched. Library callers get the same lever through the new `ensName` intent on `deploy()`/`pinExternal()` (`EnsNameIntent`, `resolveSiteMetadataToWrite`, `assertEnsNameIntent`, `EnsNameInferenceError`, exported from the package root). Resolving eth.limo warming FROM this metadata remains the on-box loop's own change.

- 081395d: Store each site in MFS as a WRAPPER directory — `/sites/<id>/content` (the UnixFS root CID, where the site's CID used to sit directly) plus `/sites/<id>/metadata.json` (the per-site metadata `{ensName?, mode}`) — so a site's metadata travels with the site on the node and the on-box loop can read it from the thing it can see. `placeInMfs` now takes a `metadata` argument and writes the whole wrapper (`files/mkdir` the wrapper with `parents`, `files/rm` + `files/cp` the `content` subpath, `files/write` the `metadata.json`), staying idempotent: re-placing replaces content AND metadata. `discoverSites` reads the content CID from `/sites/<id>/content` and the metadata from `/sites/<id>/metadata.json`, and `DiscoveredSite` gains a `metadata` field; absent or malformed metadata reads as empty metadata rather than failing discovery. `site remove` resolves the CONTENT CID before removing the wrapper, so it still unpins the site's content, and `site list` reports the content CID too. `ensName` is preserved three-valued through write and read: a name, `""` (opt out), and absent (infer) stay distinct. `deploy` and `pin` (both entry points) record the `mode` they ran in; writing a real `ensName` and resolving eth.limo warming from it follow in their own changes.

  MIGRATION: sites placed under the OLD flat layout (`/sites/<id>` = the content CID) are not migrated in place — remove the entry (`pinnace site remove <id>`) and re-deploy/re-pin it to get the wrapper.

- 3167239: The on-box `warm` loop now resolves eth.limo warming from each site's MFS `metadata.ensName` instead of the bare "`id` ends in `.eth`" heuristic, so the `ensName` lever the client writes at deploy/pin time actually reaches the box (it reads the metadata that travels with the site in MFS). Per site, in strict precedence order:

  - an explicit NON-EMPTY `ensName` warms `https://<ensName>.limo/` — for any site id, `.eth` or not, and it OVERRIDES a `.eth` id (the name, not the identity, decides);
  - `ensName: ""` OPTS OUT: no eth.limo warm at all, even for a `.eth` id;
  - an ABSENT `ensName` on a `.eth` id INFERS the name from the id, so a `.eth`-named site still auto-warms `https://<id>.limo/` with no configuration (unchanged behaviour for existing sites);
  - an ABSENT `ensName` on a non-`.eth` id warms no ENS name.

  The site's CID is still warmed through every configured gateway in all four cases (opting out of eth.limo is not opting out of warming), and warming failures stay recorded rather than thrown — a cold gateway never fails the run. The rule is exported as `resolveEnsNameToWarm(id, metadata)` from the package root, next to the write-side `resolveSiteMetadataToWrite`, so both sides of the three-valued `ensName` (a name / `""` / absent) are defined in one place.

### Patch Changes

- dded552: Add `filesWrite(path, bytes)` and `filesRead(path)` to `KuboRpcClient`, so the client can create-or-replace and read an MFS file (the channel a site's `/sites/<id>/metadata.json` will travel on). `filesWrite` posts `files/write?arg=<path>&create=true&parents=true&truncate=true` with the bytes as a `multipart/form-data` `file` part (Kubo's file-upload contract), so a re-write fully REPLACES the file rather than appending into it; `filesRead` posts `files/read?arg=<path>` and returns the bytes. Both carry the node's bearer token and raise the loud `KuboRpcError` (endpoint + status) on any non-2xx, including a path that does not exist.
- 194c749: Add a `pinnace` logo (SVG mark + wordmark lockup, `assets/logo.svg` / `assets/logo-mark.svg`) and document install as a per-project DEV DEPENDENCY instead of a global install. The README now shows `npm install --save-dev pinnace` (`pnpm add -D pinnace`) run via `npx pinnace …` or a `package.json` script, so the version is pinned in `package.json` and CI uses exactly that version; the machine-wide `npm install -g` remains only where it belongs, on the nodes, done for the operator by the generated cloud-init. The `.env`/`.env.local` cwd auto-load note is reworded accordingly (it applies to `npx pinnace …` just the same).
- d85f969: Bump the cloud-init pinned agent version (`DEFAULT_PINNACE_VERSION`) to `0.7.0`, so a freshly provisioned box installs the release that carries the MFS site-metadata reshape rather than the previous `0.6.0`. A box boot stays reproducible (the version is pinned, never floating `latest`), and it remains overridable per box via `ProvisionInput.pinnaceVersion`.
- 7749345: Docs: the package README (what npm shows) and the root README now describe the MFS-metadata model instead of the retired config-first one.

  - `pinnace.json` is shown as INFRASTRUCTURE only (`hosts`, `gateways`) in every example; the `sites` array is gone.
  - The config file is documented as OPTIONAL, with a worked `--endpoint <url>` example (one publisher node on the command line, token still env-only from `PINNACE_HOST_PUBLISHER_TOKEN`), plus the arg-tier note that `--endpoint` replaces the file's hosts while `--host-endpoint.<name>` overrides one declared host.
  - Per-site `mode` and `ensName` are documented as MFS metadata written at deploy/pin time: `--set-mode ipfs|ipns` > the mode stored in the site's `metadata.json` > `ipfs` (omitting preserves; no `--unset-mode`), and the three ensName states (`--set-ens-name <name>`, bare `--set-ens-name` to restore inference, `--unset-ens-name` to opt out) plus omit-preserves and the `.eth`-id auto-inference. A new walkthrough step shows that changing a site's metadata is just a re-`deploy`.
  - The MFS wrapper `/sites/<id>/{content,metadata.json}` is described in the mental model as what `status`, gateway warming and the on-box loop discover.
  - The command reference matches the real CLI (`--set-mode`/ens flags on `deploy` + `pin`, and the `--endpoint`/`--gateways`/`--host-endpoint.<name>`/`--host-token.<name>` globals), and the package README's ADR link is absolute so it is not broken on npm. The post-install smoke test is now `pinnace version` (`pinnace --help` is not a command), and the `--endpoint` examples put the flag after the verb, where the CLI accepts it.

## 0.6.0

### Minor Changes

- eb9fc38: `pinnace pin <cid> --as <name>` gains `--mode ipfs|ipns`. The default `ipfs` is unchanged (fetch + pin on every node, tracked in MFS at `/sites/<name>`, addressed by the immutable `ipfs://<cid>`). `--mode ipns` ADDS your OWN stable name for content you mirror: the per-site key derived from the env-only master + the `--as <name>` id is imported onto the PUBLISHER node (the same `key/import` `promote` makes, skipped when the publisher already holds it), which then signs `name/publish arg=/ipfs/<cid> key=<name>`. The CLI prints the resulting `ipns://<id>` — the same `k51...` `pinnace derive <name>` prints, so you can set a contenthash before ever pinning. Re-pinning a NEWER CID under the same `--as <name>` re-publishes, so the name follows the new snapshot while staying stable.

  The pin still fans out to EVERY node; only the publisher signs (a replica is keyless and never signs — it re-announces via the on-box `mirror` timer, and because the pin sits at `/sites/<name>` with a same-named key on the publisher, an ipns-mode pin inherits the deployed-site failover machinery for free). `--mode ipns` with no publisher among the targets (a publisher-less config, or `--host` pointing at a replica) is a LOUD refusal before any node is touched, as is an unset `PINNACE_MASTER`.

  Under it: `pinExternal` takes `mode` + the `derived` key and its targets carry an optional `role`; per-node results now report `published`/`ipns`, and a failed publish is its own `PinStageError` stage (`publish`, the content IS pinned). The `key/list` + `name/publish` call shape moved into one shared home (`lookupIpnsKeyId` + `publishSiteRecord`, exported), now used by deploy's ipns mode, `pin --mode ipns` and the on-box republish timer alike, so the record lifetime/ttl cannot drift between them.

- f184eda: `pinnace pin` can now MIGRATE from an existing IPNS name: `pinnace pin --from-ipns <source-ipns-name> --as <name> [--mode ipfs|ipns]`. A pin takes EXACTLY ONE source, the positional `<cid>` XOR `--from-ipns <name>` (both, or neither, is a loud usage error). With `--from-ipns`, pinnace resolves that SOURCE name (`name/resolve`, on the first reachable target) to the cid it points at right now, prints `resolved ipns <source> -> <cid> (via <node>)`, and then runs the UNCHANGED pin flow on that cid: the redundant `pin/add` on every node, the MFS placement at `/sites/<name>`, and, with `--mode ipns`, the publish under the operator's OWN master-derived key.

  That makes ENS migration one command: `pinnace pin --from-ipns <src> --as ronan --mode ipns` pins the source's current content on your nodes and prints `ipns://<your-id>` to point `ronan.eth` at. What you get is YOUR OWN name over a SNAPSHOT of someone else's content: no key changes hands, and nothing follows the source afterwards. Pulling a newer snapshot is re-running the same command (it re-resolves and re-publishes; your name stays stable, only the cid it points at moves), and the CLI says so on every migrate. A source name that resolves on no node is a loud `PinSourceResolveError` (exit 1) carrying Kubo's own message, never a silent success.

  Under it: `KuboRpcClient.nameResolve(name)` issues `name/resolve?arg=/ipns/<name>&recursive=true` with the node's bearer and parses the returned `/ipfs/<cid>` (a bare `k51...`, an `/ipns/<id>` path and an `ipns://<id>` address all normalise; a non-2xx raises the usual loud `KuboRpcError`). `pinExternal`'s `cid` became optional next to the new `fromIpns`, exactly one of which is required, and its result reports `fromIpns` + `resolvedBy` alongside the resolved `cid`.

### Patch Changes

- 3cec57c: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.6.0`, the release that adds `pinnace pin --from-ipns <name>` (migrate an existing IPNS site onto your own nodes + your own IPNS name in one command).

## 0.5.0

### Minor Changes

- e330f8e: New verb `pinnace pin <cid> --as <name> [--host <name>] [--no-recursive]`: pin an ARBITRARY network CID (content you have only the CID for, not the files) REDUNDANTLY across every configured node and track it in MFS at `/sites/<name>`, so it is gateway-warmed, reported by `status`, and visible on the dashboard exactly like a deployed site. `--host` narrows the fan-out to one node; `--no-recursive` pins the root block only. This makes the operator's own boxes a self-hosted pinning service for external content, not only for their own deploys.

  Under it: a new `KuboRpcClient.pinAdd(cid, {recursive})` (`pin/add?arg=<cid>&recursive=true`, bearer-guarded, loud `KuboRpcError` on non-2xx) and a new core `pinExternal({targets, cid, name, recursive})` export that fans `pin/add` + the existing `placeInMfs` across nodes with deploy's `Promise.allSettled` partial-failure semantics (a non-empty success subset is still success). Per-node failures name the stage that failed (`pin` = Kubo could not fetch/retrieve the content, `place` = the MFS placement) via the new `PinStageError`. Note that `pin/add` BLOCKS while Kubo fetches the DAG and no client-side timeout is imposed; removing a pinned CID uses the existing `pinnace site remove <name>` (MFS entry + unpin), not a new verb.

### Patch Changes

- ecfba50: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.5.0`, the release that adds `pinnace pin <cid> --as <name>` (pin an arbitrary external network CID redundantly across nodes, tracked in MFS).

## 0.4.0

### Minor Changes

- 1158bc6: `pinnace node status` now renders a human dashboard page: alongside the machine-readable `status.json` it writes an `index.html` into the node's dashboard dir, so the dashboard vhost ROOT (`https://<dashboard-domain>/`) shows a readable per-site table (site `id`, gateway-linked `cid`, gateway-linked `ipns` id when present, and `announced` / `gateway` ok/no indicators) with the node's PeerID and the `generated` timestamp in the header.

  The page is a single self-contained static file (inline CSS, no external assets, no client-side JS) rendered by the new pure `renderStatusHtml(report)` export from the SAME report `status` already gathers (nothing is re-fetched), and it stays fresh via `<meta http-equiv="refresh">` (default `DEFAULT_STATUS_REFRESH_SECONDS` = 300s, chosen against the ~15min on-box `status`-timer cadence, overridable per render). Both outputs are written under the configured dashboard dir only; the `status.json` payload is unchanged.

### Patch Changes

- 9f31553: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.4.0`, the release that adds the rendered `index.html` status dashboard (`pinnace node status` writes a human-readable per-site page to the dashboard vhost, auto-reloading via meta-refresh).

## 0.3.5

### Patch Changes

- ea0d850: Fix the on-box `pinnace node` systemd timers failing with `203/EXEC`: they hardcoded `/usr/local/bin/pinnace`, but a nodesource `npm install -g` puts the bin at `/usr/bin/pinnace` (npm global prefix `/usr`). The units now resolve the bin via PATH (`ExecStart=/usr/bin/env pinnace node <verb>` with an explicit `Environment=PATH=/usr/local/bin:/usr/bin:/bin`), so they work regardless of the npm prefix.
- ea0d850: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.5`, the release that resolves the on-box `pinnace` bin via PATH so the node timers do not 203/EXEC on a nodesource npm prefix.

## 0.3.4

### Patch Changes

- 1e7705d: Fix the true root cause of the fresh-box crash-loop: `ipfs-setup.sh` calls `ipfs --version` as ROOT right after installing Kubo, but cloud-init's `runcmd` provides no `HOME`, and the ipfs binary refuses to run without one (`Error: $HOME is not defined`). Under `set -euo pipefail` that aborted the script at its FIRST ipfs call — before the `ipfs` user, the datadir, and `ipfs init` — so a genuinely fresh box never initialised Kubo and crash-looped (502 through Caddy). The script now exports a default `HOME` up front (`export HOME="${HOME:-/root}"`); the per-user `sudo -u ipfs` calls still override it with the ipfs user's home. A test asserts the export is emitted.
- 1e7705d: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.4`, the release that exports a default `HOME` in `ipfs-setup.sh` so the script's root-run ipfs calls do not abort a fresh boot.

## 0.3.3

### Patch Changes

- c891abf: Fix the ROOT cause of the fresh-box Kubo crash-loop: `ipfs-setup.sh` ran `ipfs init` / `ipfs config` via `sudo -u ipfs env IPFS_PATH=…` WITHOUT passing `HOME`. `sudo` does not inherit `HOME`, so `ipfs` aborted with `Error: $HOME is not defined`, which under `set -e` aborted the whole setup script before the datadir/config were created — so a truly fresh box never initialised Kubo and crash-looped. Every `sudo -u ipfs env … ipfs …` call now passes `HOME=/var/lib/ipfs`.

  Also: create the datadir in a `runcmd` step BEFORE the `ipfs.service` is enabled (not via `ExecStartPre`). The removed `ExecStartPre=+install -d /var/lib/ipfs` was a catch-22 — the unit's `ReadWritePaths=/var/lib/ipfs` makes systemd fail namespace setup (`226/NAMESPACE`) when the path is missing, before any `ExecStartPre` (even `+`) can run. Snapshot/invariant tests now assert every `sudo -u ipfs` call carries `HOME` and the datadir is created in `runcmd`.

- c891abf: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.3`, the release that fixes the root-cause `$HOME`-not-defined abort in `ipfs-setup.sh` and creates the datadir in `runcmd` before the unit starts.

## 0.3.2

### Patch Changes

- a51c5d7: Fix boot-blocking bugs in the emitted cloud-init found on a fresh Debian 13 box:

  1. **`Provide.Interval` is not settable on Kubo 0.38.1** (`ipfs config` errors "not found / maybe use --json" even WITH `--json`), so setting it aborted `ipfs-setup.sh` under `set -e`, leaving the box half-provisioned. It is optional with a built-in default, so the generator no longer emits it (only `Provide.Strategy` is set).

  2. **The daemon crashed with "denylists: permission denied".** Kubo's nopfs plugin reads `$HOME/.config/ipfs/denylists`; with `HOME` unset in the systemd unit it fell back under `/home/ipfs`, which `ProtectHome=true` hides. Added `Environment=HOME=/var/lib/ipfs` so the lookup stays inside the writable datadir.

  3. **`226/NAMESPACE` crash-loop** when `/var/lib/ipfs` was missing at unit start (the hardened unit's `ReadWritePaths=/var/lib/ipfs` fails namespace setup). Added `ExecStartPre=+/usr/bin/install -d -o ipfs -g ipfs /var/lib/ipfs` to guarantee the datadir before the sandboxed daemon starts.

  Snapshot/invariant tests guard all three.

- a51c5d7: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.2`, the release that adds `Environment=HOME=/var/lib/ipfs` to the Kubo unit (fixing the nopfs denylists / ProtectHome crash) and drops the unsettable `Provide.Interval` config line.

## 0.3.1

### Patch Changes

- 8df4100: Fix two boot-blocking bugs in the emitted cloud-init found on a fresh Debian 13 box:

  1. `Provide.Interval` was set without `--json`, so `ipfs config Provide.Interval "12h"` errored ("not found, maybe use --json") and, under `set -e`, aborted the whole `ipfs-setup.sh` script, leaving the box half-provisioned (Kubo never initialised). Now emitted as `cfg --json Provide.Interval '"12h"'`.

  2. If `ipfs-setup.sh` aborted before creating `/var/lib/ipfs`, the hardened `ipfs.service` (with `ReadWritePaths=/var/lib/ipfs`) failed namespace setup at startup (`226/NAMESPACE`) and crash-looped. Added `ExecStartPre=+/usr/bin/install -d -o ipfs -g ipfs /var/lib/ipfs` so the datadir is guaranteed (as root, idempotent) before the sandboxed daemon starts. Snapshot/invariant tests guard both.

- 8df4100: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.1`, the release that fixes the `Provide.Interval --json` boot-abort and guarantees the Kubo datadir before the sandboxed daemon starts.

## 0.3.0

### Minor Changes

- 31da7cb: Auto-load `.env` / `.env.local` from the cwd at CLI startup via `ldenv`'s `loadEnv()`, so a global `npm install -g pinnace` gets the env-only secrets model with no `pnpm ldenv` dev wrapper.

  - The `pinnace` bin now calls a thin startup shim (`src/cli/startup.ts` `main()`) that runs `loadEnv()` (reads `.env` then `.env.local` from the cwd, `.env.local` overriding, MUTATES `process.env`) BEFORE `run()` reads env. `loadEnv()` does NOT override an already-exported value, so an explicitly exported env var still wins over the file.
  - Effective precedence is now **CLI arg > exported `process.env` > `.env.local` > `.env` > `pinnace.json`** — dotenv slots BELOW exported env and ABOVE the config file, keeping the documented "env > file" rule intact. The master + host tokens stay env-only; `.env.local` is only a file SOURCE for those env vars, never a `pinnace.json` field.
  - `ldenv` is now a runtime `dependency` of the `pinnace` package (a published global install needs it at runtime; it was only a root devDependency before).
  - The pure `run(argv, {env})` path stays hermetic: the `loadEnv()` side effect lives ONLY in the startup shim, so unit tests inject `env` and never read a real `.env`.
  - README (package): documents that the bin auto-loads `.env.local` from the cwd for global users and the effective precedence.

  Tests isolate cwd to a temp fixture dir (with a fixture `.env.local`) and assert its vars reach the resolver, that an exported value wins over the file, that `.env` layers below `.env.local`, that an absent dotenv is a no-op, and that `run()` never reads a real `.env` (only the injected env). Every touched `process.env` key is captured + restored so no test leaks env.

  ## Decisions
  - **The `loadEnv()` call lives in a new bin/startup shim (`src/cli/startup.ts` `main()`), NOT inside `run()`.** `run(argv, {env})` is the hermetically-injected pure path (config resolution reads the injected `env`); putting the one impure, filesystem-touching step (dotenv load) in front of it keeps that path testable without a real cwd/`.env`. Alternative considered: calling `loadEnv()` at the top of `run()` (rejected: it would make every `run()` caller — including unit tests — read a real `.env`, breaking hermeticity). The shim exposes an injectable `loadDotEnv` seam purely so the ordering (loadEnv-before-run) is unit-testable; production always uses the real `ldenv.loadEnv`. Touches: `src/cli/bin.ts` (now calls `main`), the `run()` seam (unchanged, still pure).
  - **CONTEXT.md `config resolution` glossary left as `CLI arg > env (ldenv) > pinnace.json`.** dotenv is not a NEW layer — it is the `ldenv` env layer already named there; `.env.local` / `.env` are just file SOURCES that populate `process.env`, and "already-exported wins" preserves the "env > file" ordering. So this introduces no new domain concept and does not re-mean `env`. The fuller chain (exported > `.env.local` > `.env`) is documented in the package README where operators read it, not in the glossary. Touches: the shared `config resolution` vocabulary (deliberately unchanged).

### Patch Changes

- 13554a2: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.3.0`, so a freshly provisioned box installs the release that auto-loads `.env`/`.env.local` at CLI startup (via `ldenv` `loadEnv`).

## 0.2.0

### Minor Changes

- 5383b10: Make the on-box `pinnace` install pinned, reproducible, and boot-safe in the emitted Hetzner cloud-init. The install line now pins the agent (`npm install -g pinnace@${PINNACE_VERSION}`, defaulting to the published `0.1.0`) via a named `DEFAULT_PINNACE_VERSION` knob (overridable per box with `--pinnace-version`), replaces the stale `setup_20.x` NodeSource line with a current LTS via a named `DEFAULT_NODE_MAJOR` (Node 22, overridable with `--node-major`), and hardens first boot: the `ipfs` service user is created by cloud-init's `users:` module (before `runcmd`, so no step can hit "invalid user 'ipfs'"), the dashboard dir is created before the agent install, and `pinnace-setup.sh` is invoked with `|| true` so a transient npm/registry failure can never abort the boot (Kubo, the firewall, and Caddy come up regardless). Snapshot/invariant tests lock the pinned pinnace version, the Node major, and the boot-safe ordering.

  ## Decisions
  - **Pin scheme: `npm install -g pinnace@<DEFAULT_PINNACE_VERSION>` with a named default `0.1.0`, overridable via a `provision` input (`--pinnace-version`).** Mirrors the existing `DEFAULT_KUBO_VERSION` knob so a release bump is one obvious edit and a box boot is reproducible (no floating `latest`). Alternative considered: floating `latest` (rejected: non-reproducible boots, the exact bug this task closes). Touches: the `provision` command's flag surface (adds `--pinnace-version`, `--node-major`, and wires the already-typed `--kubo-version`), and the emitted `PINNACE_VERSION` env value.
  - **Node LTS default = 22 as `DEFAULT_NODE_MAJOR` (was hardcoded `setup_20.x`).** Node 20 is the oldest LTS (EOL ~2026-04) and incoherent with the repo's Node 24 toolchain; 22 is a current active LTS. Kept a named knob (not the repo's Node 24) to stay on an LTS line for a long-lived unattended box, overridable per box. Touches: the emitted NodeSource line + `NODE_MAJOR` env value. Discharges observation `cloud-init-node-major-hardcoded-and-stale.md`.
  - **Boot-safety via `users:` + `|| true` + reordering.** The `ipfs` user moves to cloud-init's `users:` module (runs before `runcmd`); the dashboard `install -d -o ipfs` runs before the agent install; `pinnace-setup.sh` is guarded with `|| true`. This addresses bugs A + B of observation `cloud-init-first-boot-ipfs-user-race-and-set-e-abort.md`. Bug C (cloud-init reporting `done` despite a failed `runcmd`) is a separate surfacing concern, out of this task's scope and left for `cloud-init-generation` follow-up. The mid-`ipfs-setup.sh` `useradd` guard is kept as an idempotent safety net (`if ! id ipfs`).

- 43ad88e: Wire the `pinnace` CLI so every documented verb runs end-to-end (no more validate-and-return-0 stubs), reusing the existing `RunContext`/`ClientDeps` injectable seam (no forked dispatch idiom).

  - **`node <verb>` (on-box):** `runNodeCli` now assembles a `NodeCommandContext` from the box env (`/etc/pinnace-node.env`, exported into the process environment by the systemd timer's `EnvironmentFile`) and invokes `runNodeCommand` (was: return 0). It builds a LOCAL Kubo client (`http://127.0.0.1:5001` + `RPC_BEARER_TOKEN`), reads `role` from `NODE_ROLE`, `sitesDir`/`recordsDir`/`cacheDir`/`dashboardDir` from `SITES_DIR`/`RECORDS_DIR`/`CACHE_DIR`/`DASHBOARD_DIR`, `publisherEndpoint` from `PUBLISHER_ENDPOINT`, and the gateway list from `WARM_GATEWAYS`, and injects the OWNED status op (`makeStatusOp`). A missing `RPC_BEARER_TOKEN` / invalid `NODE_ROLE` is a loud, named error. A live run proved that without this the on-box `republish`/`mirror` timers were no-ops (publisher never populated `/records/`, replica got `no-record`).
  - **`site <verb>`:** `runSiteCli` now assembles a per-host Kubo client (endpoint from resolved config, token env-only via `resolveHostToken`) and invokes `listSites` / `removeSite <id>` / `addSite <id> <cid>` (was: return 0). `--host <name>` selects the node; it may be omitted only when exactly one host is configured.
  - **`status` (on-box):** the production node status path now uses `makeStatusOp` (the real per-site CID/IPNS/announce/gateway report), injected at the `runNodeCli` call site, not the thin `defaultStatus` stand-in.
  - **`promote <id>` (story 14):** a new dispatchable CLI verb that derives the per-site key from the env-only master + the site `id` and invokes `promoteReplicaToPublisher` (import key + flip role) against the chosen host.
  - **cloud-init:** the emitted `/etc/pinnace-node.env` now carries the on-box PATH keys the node verbs read: `DASHBOARD_DIR=/var/www/ipfs-dash`, `RECORDS_DIR=/var/www/ipfs-dash/records` (under the dashboard dir so the publisher's exported record is served at `${DASH_DOMAIN}/records/<id>.ipns-record`, exactly where a replica's mirror fetch looks), and `CACHE_DIR=/var/lib/ipfs/records-cache` (replica fallback cache, under the ipfs user's writable home).

  Dispatch tests (mock/stub the core + the env) assert each verb calls the correct core function with correctly-resolved args and isolate env/config so the operator's real environment/config is untouched.

  ## Decisions
  - **`node` verbs read the on-box `/etc/pinnace-node.env`, NOT the operator's `pinnace.json`.** These verbs run ON a provisioned box via the systemd timer, whose `EnvironmentFile=/etc/pinnace-node.env` exports the box config into the process environment; so `runNodeCli` resolves everything from `RunContext.env` (the same seam the client verbs use), keyed by the exact env names the cloud-init emits (`NODE_ROLE`, `RPC_BEARER_TOKEN`, `SITES_DIR`, `RECORDS_DIR`, `CACHE_DIR`, `DASHBOARD_DIR`, `PUBLISHER_ENDPOINT`, `WARM_GATEWAYS`). Alternative considered: reading `pinnace.json` on the box (rejected: the box has no operator config file; the env file IS the box's config). Touches: the cloud-init env-file keys (this change adds `RECORDS_DIR`/`CACHE_DIR`/`DASHBOARD_DIR` there) and the on-box local-Kubo endpoint (`127.0.0.1:5001`, the localhost-bound RPC the cloud-init configures).
  - **`makeStatusOp` is injected at the production call site (`runNodeCli`), not made the module-level `DEFAULT_OPS.status`.** This satisfies "the production status path uses `makeStatusOp`" while keeping `node-commands.ts`'s default a safe, network-free stand-in for hermetic direct `runNodeCommand` calls (making the module default the live op would push real `delegated-ipfs.dev`/`dweb.link` fetches into any un-injected caller, including that module's own tests). The status-report module doc already anticipates this: "status delegates to the status-report core injected via ctx.ops". Alternative considered: setting `DEFAULT_OPS.status = makeStatusOp()` and updating the node-commands test to inject fakes (rejected: expands scope into another module's test to move a live-network default onto every caller). Touches: `NodeCommandOps.status` seam; the `defaultStatus` doc now states it is the fallback and production injects the owned op.
  - **On-box `CACHE_DIR = /var/lib/ipfs/records-cache`.** The record-sequence ops `mkdir -p` their own dirs, but the timers run as `User=ipfs`, so the cache must sit under a path that user can write; `/var/lib/ipfs` is the ipfs home the cloud-init creates + chowns. `RECORDS_DIR` sits under the already-created+chowned `/var/www/ipfs-dash`. Touches: the emitted cloud-init + the replica fallback path.
  - **Host selection for `site`/`promote`: `--host <name>`, omittable only for a single configured host.** A multi-host config without `--host` is a loud error (never a silent pick). Alternative considered: fan out across all hosts (rejected for `site`/`promote`: these act on ONE node, unlike `deploy`/`status` which are inherently multi-node). Touches: the `--host` flag shared by `site` and `promote`.
  - **`promote <id>` verb surface.** `promote <id> [--host <name>]`: resolves the master env-only (via `resolveMasterSecret`, like `derive`), feeds the single `id` as the KDF input, derives the key (`deriveIpnsKey`), and calls `promoteReplicaToPublisher` with the chosen host's `role` as `currentRole`. This makes story 14 dispatchable, discharging the open question in `work/notes/observations/review-nits-publisher-replica-model-2026-07-24.md` (promote was core-only). Touches: the master env-only surface (shared with `derive`) and the promote/key-import core seam.

### Patch Changes

- ca2f276: Bump the emitted cloud-init's default on-box pinnace version (`DEFAULT_PINNACE_VERSION`) to `0.2.0`, so a freshly provisioned box installs the release that includes the wired-up on-box `node` agent (republish/mirror/warm/status assembling context from `/etc/pinnace-node.env`) rather than the earlier 0.1.0 where those verbs were stubs.
- c4c344d: Add a full setup README: the mental model (nodes, publisher/keyless-replica failover, master-key IPNS derivation, site `id`, modes), config + env-only secrets, and the end-to-end provision → deploy → promote → verify flow for standing up redundant IPNS-mode nodes (Hetzner), plus a command reference. Replaces the stale scaffold stub, and adds a repo root README.

## 0.1.0

### Minor Changes

- 50d29b2: Add the in-process CAR builder (`buildCar` / `writeCar`): given a site source directory it builds a Content Addressable aRchive whose root is a real UnixFS directory preserving the site structure (`index.html`, `assets/...`), using the `ipfs-car` (`createDirectoryEncoderStream`, `CAREncoderStream`) and `files-from-path` (`filesFromPaths`) libraries entirely in-process — no external CLI, no output scraping. The root CID is captured authoritatively as the LAST block the directory encoder emits and re-encoded into the CAR header, so `dag/import?pin-roots=true` pins the site root. Honors the prototype bug-fix: `filesFromPaths([sourceDir])` already yields site-relative paths, so no leading segment is stripped (the CAR root IS the site dir). Tests decode the built CAR's bytes (never trusting stdout) to assert the root is a UnixFS directory, the structure is preserved with `index.html` at the root, the header root matches the decoded root block, and identical input yields an identical CID. This is the default and primary deploy artifact (spec user stories 4-6).
- db6bfa6: Add the `install-ci` CI emitter behind a `CIProvider` seam, with GitHub Actions as the first (v1-only) implementation. `emitCi({system, buildCommand, outputDir, ...})` is a PURE core function: it returns the deploy workflow file (path + contents) plus the required repo secrets/vars report, so the CLI wrapper writes the file and prints the report. The emitted GitHub Actions workflow ports the reference Action's shape (checkout, setup-node, install, build, a deploy step reading the multi-node env contract, a run summary), with two corrections vs the reference: the deploy step invokes `pinnace deploy` (this tool now owns deploy, no bash/TS drift) and the env carries the multi-node + per-site-mode semantics the deploy core enforces. The report splits `IPFS_TOKEN` (secret, comma-separated tokens, publisher first) from the repo variables `IPFS_API` (comma-separated endpoints, publisher first), `SITE_NAME`, and `SITE_MODE` (ipfs | ipns, default ipns). Multiple nodes serve the same CID; in ipns mode the publisher publishes the signed record and replicas mirror it. Snapshot-locked workflow + a secrets/vars-report assertion. Other CI systems are Out of Scope but slot in behind the same seam later.
- 56c86a9: Wire the thin CLIENT-facing `pinnace` CLI over the library core: the v1 verbs `provision` (emit cloud-init), `deploy <dir> <site>` (build one CAR + fan out to every configured node with per-site mode), `install-ci` (emit the CI workflow + report secrets/vars), `status` (per-site report per node), and `derive`/`ipns-id` (print a site's `k51...` IPNS id from master + keyId with NO deploy, so ENS contenthash can be set before the first deploy — user story 22). Each verb stays thin: it parses/validates args, resolves config with precedence arg > env (`ldenv`) > `pinnace.json` (reusing the `config-resolution` core seam, never re-implementing precedence), calls the matching core function, and formats output — no business logic in the CLI. The master secret is env-ONLY (via `resolveMasterSecret`), never read from the file, even as a decoy. Config/env/output and the core functions are injectable through a `RunContext`/`ClientDeps` seam (mirroring the `NodeCommandOps` pattern), so dispatch is unit-tested by stubbing the core and asserting each verb calls the right function with correctly-resolved arguments — without a process and without touching the operator's real environment or config. The same operations remain callable as a TypeScript API through the core (user story 20).
- 87b6e40: Add a global `--config <path>` flag to the `pinnace` CLI so the config file can live anywhere (e.g. `runbook/pinnace.json`), not just `./pinnace.json`. `--config` is a GLOBAL flag consumed in `run()` before the command and stripped from the per-verb argv (so a verb parser never mis-reads it), threaded into config loading through the existing injectable `RunContext.loadConfigFile` seam (whose signature widens to `(path?: string) => PinnaceConfigFile`). Default behaviour is UNCHANGED: with no `--config`, `./pinnace.json` is read if present and its ABSENCE stays a benign empty config (a config file is optional). But an EXPLICITLY named `--config <path>` that is missing / unreadable / invalid JSON FAILS LOUD (a `ConfigLoadError` naming the path, exit 1) rather than silently resolving to an empty config, because an operator who named a file has claimed it exists and a typo'd path would otherwise surface as confusing downstream "no hosts configured" errors. Precedence is unchanged (CLI arg > env > file); `--config` only chooses WHICH file is the file layer, and no secret gains a file path (master/token stay env-only). Tests drive the flag through the injectable loader and real temp files, isolating the operator's real `./pinnace.json` and real env.
- f24586f: Fix the emitted cloud-init to configure Kubo's `Provide.Strategy` / `Provide.Interval` instead of the deprecated `Reprovider.*` keys, which the pinned Kubo (v0.38.1) FATALs on at startup. Previously a provisioned node crash-looped and never came up; now the emitted config boots cleanly, guarded by a snapshot invariant that forbids any `Reprovider` key.
- 4c210e7: Generate a Kubo node's cloud-init YAML programmatically in TypeScript behind a `HostProvider` seam, with `hetzner` as the first implementation (`provision(input)` returns a ready-to-paste `cloud-init.yaml` from a host/site/role config). This replaces the superseded shell `sed`-template prototype. Only host-specific provisioning lives behind the seam; deploy/publish/status stay host-agnostic (they speak only Kubo RPC), so a new host slots in later without touching them (user story 21). The emitted YAML encodes the hardened-node invariants ported (not copied) from the reference: Kubo as a hardened systemd unit; ufw opens 4001 TCP+UDP + 80/443 but NEVER 5001/8080 raw (API + gateway bound to localhost); discoverability (`Routing.AcceleratedDHTClient` + `Routing.Type auto` + `Reprovider.Interval`/`Strategy`); Caddy HTTPS + bearer API reverse proxy. Per ADR-0002, the cloud-init does NOT bake the reference's bash loop scripts: it INSTALLS the `pinnace` binary on the box and schedules `pinnace node republish|mirror|warm|status` on role-gated systemd timers, with `NODE_ROLE` written from config so republish/mirror self-gate (all timers safe on every box). Snapshot + invariant tests lock the emitted YAML and the security properties.
- 2d40741: Add config resolution: every setting resolves CLI arg > env (via ldenv) > `pinnace.json`, over a typed schema for hosts (endpoint, token, role, publisherEndpoint) and sites (name, mode, keyId, ensName, sourceDir, optional external key). The master secret is env-only by construction (`resolveMasterSecret` has no file path); a `master` field placed in `pinnace.json` is provably ignored.
- b1cf582: Two config-model corrections in `config-resolution` + its consumers.

  (1) The bearer **token** is now ENV-ONLY by construction, exactly like the master secret: `HostConfig` (the `pinnace.json` host schema) has NO `token` field at all, so a token can never live in the config file (a stray `token` in a file object is ignored, mirroring the master decoy). A host's token resolves ONLY as `CLI > env(PINNACE_HOST_<NAME>_TOKEN)` via the new `resolveHostToken`; an unresolved (or empty) token is a LOUD `MissingHostTokenError` naming the exact env var (e.g. `host 'publisher' has no token; set PINNACE_HOST_PUBLISHER_TOKEN`), never a silent `""` / downstream 401. The failure is LAZY: resolved per host only when an operation (deploy/status) actually builds that host's client, so a configured-but-unused host never blocks unrelated work.

  (2) A site is now identified by ONE value: `id`. Both `name` and `keyId` are removed from `SiteConfig`, replaced by a single `id` used as BOTH the MFS entry (`/sites/<id>`) AND the frozen KDF input (ADR-0001 unchanged; the derivation keeps its internal `keyId` parameter but the config/user surface feeds `id` into it). `SiteConfig` becomes `{ id, mode, sourceDir, ensName?, externalKey? }`; `ensName?` is retained as the optional eth.limo-warming hint (not identity, never a derivation input). The CLI reflects the single id (`deploy <dir> <id>`, `derive <id>`; the `--key-id` flag is removed), and every site-`name` consumer (deploy MFS placement + publish key lookup, status, warm, site-management, node record-sequence, and the operational result/context `name` fields on `DiscoveredSite`/`SiteOutcome`/`SiteStatus`/`SiteListing`/`Remove`/`AddSite`) is renamed to `id`. Because the one `id` is both the MFS entry and the keystore key name, deploy's publish lookup and key-import's import name agree by construction (this SUBSUMES `unify-ipns-key-name-convention`). CONTEXT.md updated: the `keyId`/`ENS name` split is replaced by a single site `id`, `token` is documented as env-only, and `ensName` as the optional eth.limo-warming hint.

- 139da9a: Add the host-agnostic **deploy** core operation (`deploy`; spec user stories 4, 6, 7): build a site's CAR ONCE (via the `car-build` seam), then fan out across every configured node (each with its OWN bearer token) so all nodes serve the IDENTICAL CID with no single point of failure. Per node the flow is `dag/import?pin-roots=true` (import + pin) then MFS placement at `/sites/<name>` (mkdir parents / rm old / cp `/ipfs/<cid>`, reusing the exported `placeInMfs` helper so warm/republish/status auto-discover the site). The per-site **mode branch** is wired here: `ipfs` mode does land+pin+MFS ONLY (no key, no publish), while `ipns` mode ADDS the publish path (`key/list` then `name/publish`) and ONLY on a publisher target whose publish switch is not disabled; a `replica` (or a publish-disabled publisher, the prototype's `PUBLISH_IPNS=0`) lands content but NEVER signs. Deploy assumes the publisher already holds the site key (looked up via `key/list`, imported by the sibling `key-import-publisher` task) and does NOT `key/gen`/`key/import`; if no key exists yet it lands content without signing rather than provisioning one. Fan-out mirrors the reference prototype's `Promise.allSettled` semantics: a node that fails is reported per-node (`DeployResult.failed`) without sinking the others, and a non-empty subset succeeding is still an overall `success` (some-nodes-up). Behaviour ported (not copied) from `~/searches/ipfs-hetzner/deploy-car.mjs`. Test-first, driven entirely through the recording mock Kubo API (each node its own baseUrl + token + recorded requests, no live daemon): assertions pin the exact per-mode call SEQUENCE for both modes, the same-CAR/same-CID multi-target fan-out with per-token isolation, that a replica never publishes, and the partial-failure-is-still-success behaviour.
- 1cbc1a3: Add the frozen master-key -> per-site IPNS key derivation (`deriveIpnsKey` / `deriveIpnsId`): `HKDF-SHA256(master, info = "pinnace:ipns:v1:" + keyId, 32)` -> ed25519 seed -> `k51...` IPNS id, with the ENS name deliberately never an input. `deriveIpnsId` is the no-deploy/no-network derive-and-print path (user story 22, set the ENS contenthash before the first deploy). Golden-vector tests pin the fixed (master, keyId) -> fixed seed/pubkey/id and assert keyId independence from the ENS name, and ADR-0001 records the frozen scheme (KDF, the exact `pinnace:ipns:v1:` info prefix carrying the version, the empty-salt default, keyId-as-info source, and the ed25519-from-32-bytes step) and why it must never change once names are live.
- 71eac2d: Import the derived per-site IPNS key into the PUBLISHER node's keystore (`serializeIpnsKeyForImport` / `importIpnsKeyIntoPublisher`). The derived ed25519 keypair is serialized into the `libp2p-protobuf-cleartext` `PrivateKey` form `ipfs key import` expects (`0x08 0x01 0x12 0x40` + the 64-byte seed||pubkey `Data`) and POSTed via Kubo `key/import` under the site key name. Import is publisher-only: a `replica` import is REFUSED (`KeyImportRoleError`) with no RPC issued at all, so replicas stay keyless. The client supplies key MATERIAL only; the node signs IPNS records itself via `name/publish` (a separate concern). Tests at the mock Kubo RPC seam pin the serialized bytes (from the golden-vector key), assert the key lands via `key/import` on the publisher with the bearer token, that a replica is refused touching the node not at all, and that the import path issues ONLY `key/import` (no `name/publish`/`routing/put`) and reaches for no client-side signing primitive. ADR-0003 records the load-bearing invariant that client-side key derivation is NOT client-side record signing (spec Out of Scope C-1): the client hands over material, the node is the sole record signer and sequence-number writer.
- f24586f: Fix `KuboRpcClient` file uploads to use `multipart/form-data` (via `FormData`) for `dag/import`, `add`, and `key/import`, matching Kubo's real HTTP contract. Previously these sent a raw `application/octet-stream` body, which real Kubo rejects with `400 file argument 'path' is required` (so `deploy` could not import a CAR against a live node). The mock now enforces the multipart contract so the regression is caught without a live daemon.
- f24586f: Fix `KuboRpcClient.routingPut` to send the signed IPNS record as a `multipart/form-data` file part named `value-file` (the field Kubo requires), completing the multipart-upload fix. Previously it sent a raw body, which real Kubo rejects with `400 file argument 'value-file' is required` (so a replica could not `routing/put` re-announce a record against a live node).
- f647e3f: Add a typed per-node Kubo RPC client (`KuboRpcClient`) wrapping `POST /api/v0/...` with `Authorization: Bearer <token>`, covering `add`, `dag/import?pin-roots=true`, `files/{mkdir,rm,cp,ls,stat}`, `key/{list,gen,import}`, `name/publish`, `routing/{get,put}`, `id`. Non-2xx responses raise a loud `KuboRpcError` naming the endpoint + status. Ships a recording `MockKuboApi` fixture (the primary test seam sibling operations reuse), so all behaviour is proven over HTTP with no Kubo binary.
- 7b9ee5a: Add the on-box `pinnace node <verb>` command surface (`republish`, `mirror`, `warm`, `status`): the recurring loop the same `pinnace` binary runs ON a Kubo node under cloud-init systemd timers, each a thin wrapper over core logic against the LOCAL Kubo RPC. Sites auto-discover from MFS `/sites/*`; `republish` (publisher) and `mirror` (replica) self-gate on `NODE_ROLE` (a wrong-role verb is a clean no-op that touches no Kubo RPC, so scheduling all timers on every box is safe); `warm` re-fetches each CID through the configured gateways and `.eth` names via eth.limo; `status` reuses the `status-report` core logic and writes the dashboard JSON. The record sequence (`publisher-replica-model`) and the per-site status checks (`status-report`) are injectable core ops behind the same seam; this task ships the command surface, role-gating, `warm`, and thin defaults. ADR-0002 records the boundary: Kubo owns pinning (`dag/import --pin-roots`) + provider-record freshness (`Reprovider.Interval`); pinnace's on-box loop owns only IPNS republish/export + mirror/fallback + warm + status; the client CLI and the on-box agent are ONE binary.
- d00c19a: Add the publisher / keyless-replica IPNS record machinery (spec C-2 model; user stories 12, 13, 14) as a dedicated core module (`src/publisher/record-sequence.ts`), so a shared IPNS name stays reachable with a grace window even if the publisher dies. Exactly ONE publisher per name refreshes the record's validity by re-SIGNING it (`name/publish`, ~72h lifetime / ~1h ttl) and EXPORTS the raw signed record (`routing/get`) plus its ipns id to a records dir (`republishAndExport`). Keyless REPLICAS fetch the publisher's exported record, re-announce it (`routing/put`), and FALL BACK to their last cached record when the publisher endpoint is unreachable (`mirrorAndReannounce`) — they NEVER sign (no `name/publish`), upholding the "no client-side record signing" invariant (spec Out of Scope C-1, ADR-0003). The record sequence has a SINGLE implementation (ADR-0002): the on-box `pinnace node republish|mirror` verbs delegate to this core through their `NodeCommandOps` seam via `makeRepublishOp`/`makeMirrorOp` (mirroring how `status-report` supplies the `status` op), so client and box run the same code with no bash/TS drift. `promoteReplicaToPublisher` (story 14) recovers a name without content downtime by reusing the `key-import-publisher` seam to import the derived key and flip the role to publisher, within the record's validity window. Behaviour ported (not copied) from the reference cloud-init scripts `ipfs-ipns-publish.sh` / `ipfs-ipns-mirror.sh`. Proven mock-green at the mock Kubo RPC boundary + a fake publisher endpoint (the full export -> fetch -> `routing/put` -> fallback-to-cache sequence, plus replica-never-signs); a self-skipping live failover smoke test (`record-sequence.live.test.ts`) is shipped opt-in via env for the `verify-ipns-failover-live` follow-up task and touches no real infra by default.
- f24586f: Add the npm Trusted-Publishing (OIDC) release workflow (`.github/workflows/release.yml`) and a `release:ci` script, and set changeset access to `public` so `pinnace` publishes to the public npm registry. Landing changesets on `main` opens a "Version Packages" PR; merging it publishes the package via tokenless OIDC with provenance.
- 4c1ec70: Scaffold the `pinnace` package: a pnpm-workspace member (ESM, NodeNext, strict TS, tsc→dist, vitest, changesets) exposing BOTH a library API via `exports["."]` and a thin `pinnace` bin. Establishes the core-vs-cli seam every subsequent tracer-bullet task builds on. Licensed AGPL-3.0-only.
- 62f4a89: Add first-class **site management** (the `site` namespace; spec user stories 4, 15) so an operator can explicitly add, remove, and list the sites a node serves instead of relying on implicit MFS side-effects of `deploy`. Sites are auto-discovered from MFS `/sites/*` (how `gateway warming`, IPNS republish, and `status` find them), so the three core verbs manage those MFS entries + their pins over the Kubo RPC seam: **list** enumerates `/sites/*` with each site's current CID (`files/stat`) and, when a same-named keystore key exists, its IPNS id (`key/list`); **remove** issues `files/rm /sites/<name>` FIRST (so the site immediately drops out of warm/republish/status auto-discovery) and THEN `pin/rm <cid>` to unpin the content so storage is reclaimed (the unpin is best-effort: a never-pinned site still removes cleanly, reported as `unpinned:false` rather than throwing); **add** places an already-imported `/ipfs/<cid>` into MFS `/sites/<name>` (mkdir parents / rm old / cp) WITHOUT building or importing a CAR. `add` is a DISTINCT verb, not an alias over `deploy`: it is deploy's MFS-placement step in isolation for exposing an existing CID as a site, and `deploy` is expected to reuse the exported `placeInMfs` helper for that step. Adds a `pinRm` (`pin/rm`) method to the Kubo RPC client (the counterpart to `dag/import --pin-roots`) and a thin `pinnace site <verb>` CLI router. Test-first, driven entirely through the recording mock Kubo API (no live daemon, no shared location).
- e47e5c4: Add the `status` core operation (spec user story 18): pinnace's discoverability verification surface. For every site auto-discovered from MFS `/sites/*` (over the Kubo RPC seam) it reports four fields so an operator can confirm a deploy landed everywhere: the current CID (`files/stat`), the IPNS id (from `key/list` if a same-named key exists, else absent for ipfs-mode sites), whether the NETWORK announces this node for the CID (an external delegated-routing providers lookup at `delegated-ipfs.dev` whose `.Providers[].ID` list contains this node's PeerID from `id`), and whether a COLD public gateway serves it (a `dweb.link` range-request HTTP probe). The two external checks are INJECTABLE (`ProvidersLookup`, `GatewayProbe`) so tests run against a fake HTTP layer and never the live network; production supplies `fetch`-backed defaults. Both checks fail SOFT: a routing error reports `announced=false` and a gateway error reports `gatewayServes=false`, never a throw, so one flaky endpoint cannot fail the whole report. `makeStatusOp` adapts this core into the on-box `node status` verb's injectable `NodeCommandOps.status` seam. The check shapes are ported (not copied) from the reference prototype `status.sh`. Tested entirely against the mock Kubo API plus the two injected fakes.
