# Changelog

All notable changes to `optimization-job-api` and `optimization-runner`
(`optimization-run`, `optimization-mcp`) are documented here. Both crates
share one version. Until 0.2.0 the crates lived in fcmaes-rust, LP-IP-craft
and SQP-craft; worker repositories depend on them through git at a pinned
revision. 0.3.0 is the first version on crates.io.

## [Unreleased]

### Changed

- The registry records in `docs/discovery/` name optimization-jobs 0.6.0,
  installed from crates.io on 28 November 2026.
- The domain-evaluator tutorials install `fcmaes` 2.4.0 (was 2.3.0), the
  structured tutorials `lp-ip-craft` 0.35.0 (was 0.33.0) and `fcmaes-rust`
  0.6.0 (was 0.5.0). Since LP-IP-craft recorded its chapters with 0.34.0 and
  later, the structured tutorials had failed against 0.33.0 since 30 November.
  LP10 and X1 are recorded again: objectives are unchanged, the X1 MIP takes
  10 nodes and 13 iterations instead of 11 and 14, and the summaries carry
  the new version labels and option keys. The simulator lessons keep their
  pins; they were not rerun.
- The guide (both copies) names `fcmaes-core` 0.6 and `lp-ip-craft` 0.35 in
  its Rust snippet, CPython 3.14 for fcmaes and fcmaes-rust, and what
  `hansen_reference` adds in fcmaes 2.4.0 and fcmaes-rust 0.6.0. The
  catalog, the release history and the registry records in `docs/discovery/`
  name the releases of 11 and 14 December 2026, which were installed from
  PyPI and crates.io on 14 December and ran. `docs/job-api.md` names crate
  version 0.6.0.

## [0.6.0] - 2026-11-28

An MCP feature release. On MCP 2026-07-28, informally "MCP 2.0",
`optimization-mcp` now serves three skills, output schemas for three tools
and a result viewer, and has an experimental file upload that is off by
default. The worker SDK `optimization-job-api` is unchanged, and the job
envelope `optimization.job/0.1`, the worker protocol and the result contract
`optimization.result/0.2` behave as in 0.5.0. `optimization-run` is
unchanged. Handshake clients keep their tools and gain `view_result`. The
worker repositories still pin this repository by git revision.

### Added

- MCP 2026-07-28 serves Resources and three Skills beta workflows generated
  from the agent guide: `choose-optimization-solver`, `run-optimization-job`
  and `interpret-optimization-result`. `skills/list` and `skills/get` need
  no client capability. The existing guide tool stays available on each
  revision.
- Publish output schemas for `put_input`, `get_job` and `wait_job` on
  2026-07-28. Each describes the success shape and the coded error, and
  leaves room for further fields.
- `view_result` reports one selected task and serves a read-only MCP App
  for a MODE Pareto front or MAP-Elites archive. Apps clients can page
  through larger results with the app-only `view_result_page`. The server
  now has sixteen general tools.
- `--files-endpoint` enables draft Files uploads over a separate data
  connection, through `upload_input`, for clients that declare the
  extension. Uploads are verified before they enter the input store. The
  option takes a bare `https` origin, or `http` on a loopback host; the
  transfer endpoint is a separate process and none is shipped. The draft
  can change, and so can this tool.
- A CI job runs the official TypeScript client 2.4.0, the Tasks extension
  0.2.3 and MCP Inspector 2.17.0 against the release binary. They need Node
  for tests only.

### Fixed

- Include the required result discriminator on tool results nested inside
  completed MCP Tasks. Test recovery and cancellation with the official client.

### Changed

- Name the MCP 2026-07-28 stateless protocol, Tasks and the handshake
  revisions supported since 0.3.0 in the README, crate README and agent guide.
- On 2026-07-28, a `tools/list` request that declares the Apps or Files
  extension gets a listing with one more tool, marked private and
  immediately stale. The general listing keeps its public one-hour hint.
- `optimization-runner` depends on `base64` and `hmac` for the upload's
  signed retry state.
- The tutorials install the releases of 27 November 2026: the domain-evaluator tutorials `fcmaes` 2.3.0 (was 2.2.0), the structured tutorials `lp-ip-craft` 0.33.0 (was 0.29.0), `sqp-craft` 0.21.0 (was 0.20.0) and `fcmaes-rust` 0.5.0 (was 0.4.0), the simulator tutorial the same three (`sqp-craft` was 0.17.0). The domain-evaluator smoke summaries match; in the structured chapters only labels change. X1 and LP10 record `lp-ip-craft` 0.33.0 and the three effective options that LP-IP-craft added since 0.29.0 (`adaptive_root`, `integer_equality_presolve`, `diagnostics.unweighted_node_retries`); every other recorded value is unchanged.
- The structured-tutorials workflow compares each repository's chapters with that repository's own `compare_results.py` where it has one, so LP-IP-craft's chapters ignore the version label of its native backend, as its own CI does. Other chapters still use SQP-craft's.
- The guide's Rust snippet names `fcmaes-core` 0.5, `lp-ip-craft` 0.33 and `sqp-craft` 0.21, and says what changes with fcmaes 2.3.0 and fcmaes-rust 0.5.0. The catalog, the landing page's availability lines and the registry records in `docs/discovery/` name the four releases, installed from PyPI and crates.io on 27 November 2026.
- The tutorials install the releases of 20 November 2026: the domain-evaluator tutorials `fcmaes` 2.2.0 (was 2.1.0), the structured and simulator tutorials `fcmaes-rust` 0.4.0 (was 0.2.1). The recorded summaries are unchanged: CI compares the domain-evaluator smoke summaries and both presets of the structured chapters with them.
- The landing page and the registry records in `docs/discovery/` name fcmaes 2.2.0 and fcmaes-rust 0.4.0, installed from PyPI and crates.io on 20 November 2026, and the availability date 2026-11-20. The optimization-jobs row names 0.5.0, installed from crates.io the same day.

## [0.5.0] - 2026-11-20

A runner feature release. Command jobs may declare a progress file that
`jobs progress` reads while they run; experiment-craft's adaptive campaigns
need it to prune trials and refuse a 0.4.1 runner. The worker SDK
`optimization-job-api` is unchanged, and the job envelope
`optimization.job/0.1`, the worker protocol and the result contract
`optimization.result/0.2` behave as in 0.4.1. The guide that `get_guide`
returns covers BO-craft, fcmaes 2.2.0, fcmaes-rust 0.4.0, LP-IP-craft's MIP
gap stops and CFD-craft's wind-direction model. The worker repositories
still pin this repository by git revision and move to this release next.

### Added

- Command progress: `execution.command/0.1` accepts an optional `progress` declaration (a JSON-lines file of 1 byte to 16 MiB), and `jobs progress JOB_ID [--offset N] [--limit L]` reads its complete lines while the command runs and afterwards ([`execution.command.progress/0.1`](docs/job-api/schemas/execution.command.progress-0.1.schema.json)). New error code `no_progress`. Specs without the field keep their identity; older runners refuse it as unknown. experiment-craft's adaptive campaigns use it to prune trials.
- [`docs/bo-craft.md`](docs/bo-craft.md) and a README entry for [BO-craft](https://github.com/dietmarwo/BO-craft), the experimental Bayesian optimization package that experiment-craft's adaptive campaigns call through trusted command jobs. The job layer is unchanged. The README lists fcmaes-rust's experimental `fcmaes.surrogate/2` profile. The guide's BO-craft entry followed with the next change to the shared files (see Changed).
- Two [reusable workflows](docs/shared-workflows.md) for the related repositories, with their scripts and tests. `docs-site.yml` renders the pages a repository lists in `book/SUMMARY.md` with mdBook, turns links to unrendered files into GitHub links, checks the built pages and deploys to GitHub Pages only when the caller's variable `PUBLISH_DOCS_SITE` is `true`. `evaluator-checks.yml` gives the five domain evaluators a build, their tests and validation scripts, a `SHA256SUMS` check and a link check. `scripts/check_markdown_links.py` checks the relative links and heading anchors of a repository's tracked Markdown files; CI runs it on this repository.

### Changed

- The guide (`ai-context.md` and the copy `get_guide` returns), `docs/job-api.md` and the README name the releases of 20 November 2026: the crates.io snippet uses `fcmaes-core = "0.4"`; jSO, the jSO→CMA sequence and the CMA-ES option `repair_z` need fcmaes 2.2.0 or fcmaes-rust 0.4.0, as do the PGPE fixes of fcmaes 2.2.0 and the `fcmaes.retry/1` kinds `jso` and `crfmnes_bite`; the fcmaes-rust worker lists `fcmaes.surrogate/2` (experimental); CFD-craft's worker lists `app.cfd.wind-direction` (from 0.2.0). Command progress is documented as available from runner 0.5.0 instead of "after 0.4.1".
- `ai-context.md` (and the embedded guide): an entry for BO-craft and adaptive campaigns, deferred from the 16 November BO-craft delivery; LP-IP-craft's MIP gap stops (0.30) replace "no relative-gap stop"; the crates.io snippet names LP-IP-craft 0.30 and SQP-craft 0.20.
- `docs/bo-craft.md`: BO-craft's mixed-space GPs, model answers and campaign answers, and a surrogate chooser with the measured results of BO-craft's 17 November benchmarks and fcmaes-rust's library comparison.
- The registry records in `docs/discovery/` name the published versions: optimization-jobs 0.4.1, installed from its registry on 15 November 2026, and SQP-craft 0.20.0, LP-IP-craft 0.30.0 and fcmaes-rust 0.3.0, installed on 16 November 2026.
- The CFD-craft card of the landing page describes release 0.2.0: gases and particles around buildings, city geometry, vegetation and mobile rides; the `cfd-craft` packages on PyPI and crates.io; both worker models (`app.cfd.source-allocation`, `app.cfd.wind-direction`); and links to the guide and the documentation site in place of two moved pages. The landing page no longer says that simulator entries describe source builds, and the registry availability date is 16 November 2026, when every published package in the catalog was rechecked.

### Fixed

- The structured tutorials install sqp-craft 0.20.0, the release SQP-craft's recorded chapter summaries were made with. With 0.18.0 the fresh SQP1–SQP6 and X2 summaries lacked four report fields, so the comparison failed on `main` since 16 November. X1's recorded summaries gain the same four fields from a local 0.20.0 run; every recorded value is unchanged.

## [0.4.1] - 2026-11-15

A documentation and tutorial release. The command line, the MCP tools, the
job envelope `optimization.job/0.1`, the worker protocol and the result
contract `optimization.result/0.2` behave as in 0.4.0. The packages change in
two ways: every public item of both crates is documented, and the guide that
`get_guide` returns is current. It now covers CRN-craft and CFD-craft, routes
structured smooth problems to SQP-craft's structured mode, and links the
learning paths and the domain-evaluator tutorials. The tutorials and their
workflows are in the repository, not in the packages. The solver workers
still pin this repository by git revision.

### Added

- [Domain-evaluator tutorials](tutorials/domain-evaluators/README.md): a descriptor-driven driver that runs hydro-craft and thermo-craft evaluations, seeded fcmaes searches and CLI replays directly and as trusted command jobs, with wheel and installed-file identity checks, an exact comparison helper and real-runner boundary tests. A workflow runs both ports and their experiment-craft campaigns on pull requests and weekly; a pull request uses same-named sibling branches where they exist, so a coordinated change is checked before it is merged. The ecosystem page and catalog link three learning paths by reader. The job API and the worker protocol are unchanged. Jobs set `OPENBLAS_CORETYPE=Nehalem`, record the loaded BLAS kernels and reject another kernel, so that the recorded summaries do not depend on the CPU model; `compare.py` lists the fields that differ.
- An [eight-lesson CRN/CFD catalog](tutorials/simulators/README.md), pinned setup and trusted command-job driver with source identities and sealed summary/evidence outputs. Existing protocols and registered application models are unchanged. Failed command jobs keep their execution record and sealed outputs, lesson children write no bytecode into the checkouts, and run summaries record repository state and usable CPUs (contributed by Astra, with review fixes).
- CRN-craft and CFD-craft discovery entries in the README, shared/MCP guide,
  job API reference, agent tutorial index and ecosystem catalog. The entries
  link the existing optional application workers and simulator-owned examples,
  with their supported scalar profiles and numerical scope.
- [Structured tutorials](tutorials/structured/README.md): a driver for the twenty-chapter series (LP1–LP10, SQP1–SQP6, X1–X4) that runs each chapter directly or as a trusted command job through `optimization-run`, records package versions and checkout states, and renders figures. This repository holds two chapters, [LP10](tutorials/rail-formulation/README.md) (the rail model's formulation, its relaxation and a FIFO MIP start) and [X1](tutorials/solver-choice/README.md) (one problem solved as LP, MIP, SQP and black box); the others live with their solvers. `tutorials/structured/tests` checks the mathematical and execution boundaries, and the `structured-tutorials` workflow runs the tests, both presets of all twenty chapters and the command-job route.

### Changed

- The twenty-chapter structured tutorials install `sqp-craft==0.18.0` from
  PyPI (was 0.17.0). 0.18.0 adds experimental structured SQP; the default
  dense mode the chapters use is numerically unchanged. SQP-craft's
  comparison script ignores only its own package version in the
  active-set backend label, so the recorded summaries stay valid.

- The shared guide (and the identical copy `get_guide` returns) routes
  larger smooth NLPs with small overlapping cliques to SQP-craft's
  experimental structured mode (from SQP-craft 0.18.0) and general large
  sparse NLPs to IPOPT-family solvers; the SQP-craft catalog entry on the
  ecosystem page and the directory-submission template say the same.
- README: links the [overview of the 18 related repositories](https://github.com/dietmarwo/fcmaes-rust/blob/main/docs/repositories.md).
- The structured-tutorial CI job runs on `ubuntu-24.04` instead of `ubuntu-latest`. Since `ubuntu-latest` moved to Ubuntu 26.04, the SQP3 study and both SQP5 presets differ from their recorded summaries with the same package versions (38 differences in SQP3, 3,285 and 3,880 in the SQP5 presets); on Ubuntu 24.04 all three match again.
- Every public item of both crates has a doc comment, so docs.rs documents
  all of them (it reported 40% for `optimization-job-api` 0.4.0). The job,
  result and legacy types describe each field and link the guide's sections.
  Both crates enable `missing_docs`, so CI's Clippy run, which denies
  warnings, fails on an undocumented public item. The command-line help is
  unchanged.

### Fixed

- Structured tutorial figure X4 (Thomson refinement) plotted linear bars of the energy gap, so arms at the reference (|gap| ~ 1e−11) and a small but real gap to another local minimum (+4.7e−3 in study) were invisible next to the global arm. It now plots |gap| on a log scale with a 1e−6 agreement band, signed values, first-order status, the curvature verdict and actual pair traversals.
- Figure SVGs use a fixed `svg.hashsalt`, so a rerun on the same data writes identical bytes, as the renderer's comment already claimed.
- Documentation errors:
  - The README told worker crates to depend on `optimization-job-api = "0.3"`; the crates are 0.4.
  - The guide said `jobs list` prints the newest job first; the command line lists jobs by id. Only MCP `list_jobs` sorts newest first.
  - `docs/job-api.md` now notes that a missing subcommand prints the help text, not a JSON error, with exit status 2.
  - The rail formulation tutorial called its timetable-order MIP start first-come, first-served, a name the rail chapter uses for another schedule.
  - The systems comparison lists `optimization-runner` 0.4.0.

## [0.4.0] - 2026-10-29

Opt-in trusted command jobs, checked binary file transfer and output
collection, explicit SSH placement on registered nodes with recovery, and an
execution record for every finished job. Commands and remote placement are
off unless a node owner enables or registers them, and both stay CLI-only.
The job envelope `optimization.job/0.1`, the worker protocol and the result
contract `optimization.result/0.2` are unchanged. The solver workers still
pin this repository by git revision.

### Added

- Explicit SSH `fleet` placement and a fixed `remote serve` JSON/binary helper:
  persistent node IDs (`node init`; `node identity --init` for an existing
  node), checked input snapshots, bounded transfer, strict SSH host keys, worker
  pin checks and a systemd-user/lingering prerequisite. Dispatch intent and the
  remote launch barrier preserve one selected node/attempt after lost replies;
  staging and collection recover independently of execution. A node's refusal
  is recorded there, is final for the request key and keeps its error code; a
  request that never left the coordinator leaves the job staging, and a
  repeated `fleet submit` continues or observes it.
- Fleet observation, cancellation, guarded repair, terminal execution records and
  native/output/artifact collection. Capabilities 0.3 and published node, remote
  protocol and fleet-record schemas. Fault tests cover coordinator loss, lost
  launch replies and interrupted collection; loopback OpenSSH tests use actual
  Rust workers with an explicitly simulated service manager.

- Explicitly enabled trusted command jobs (`execution.command/0.1`), sharing
  admission, supervision, cancellation and repair with optimization. Literal argv
  (the verified executable runs under the submitted `argv[0]`), explicit
  environment, checked input identity, declared outputs and no automatic
  replay; separate `execution.command.result/0.1` results carry no solver claims.
  They are CLI-only: MCP `validate_job` and `submit_job` refuse them with
  `unsupported_job_kind`, and so does every runner the MCP server starts.
- Binary `files put/get/cleanup` and `jobs collect`: bounded streaming, exact
  size/SHA-256 validation, atomic no-clobber publication and interrupted-upload
  cleanup. A local build–run–collect example and command/transfer regressions.
- `node capabilities` prints `execution.capabilities/0.3`: supported/enabled
  execution kinds, contracts, CLI command/file interfaces and transfer limits.
  It needs no initialized node and creates no root; `node doctor` and MCP
  `describe_node` include the same object. Commands default off; fleet
  placement is explicit and CLI-only.
- `jobs execution JOB_ID` prints a finished job's `execution.record/0.1`
  (`.execution.json` in the job directory): process exit code or signal,
  stop reason, containment, log references and the size and SHA-256 of the
  native `run.json`. Claims, objectives, feasibility and work stay in
  `run.json`. The record is served only when `job.json` is terminal with the
  same state and finish time: a job that has not finished returns the
  retryable `attempt_active`, and a finished one without a matching record
  (finished by an earlier runner) returns the new error
  `execution_unavailable`; nothing is backfilled. Repair records
  `not_started` containment for attempts that never reached `running`. Both
  schemas are published in `docs/job-api/schemas` and embedded in the
  runner.
- Rust tests drive the lifecycle with a test-only adapter that produces no
  optimization output (success, failure, timeout, queued cancellation, spawn
  and process-record failures). The review harness checks the capabilities,
  records with real exit codes and signals, repair records without an
  observed exit, records of old provenance and unchanged records on repeated
  requests.

- A [rail-traffic prompt tutorial](tutorials/agentic/rail-traffic/README.md) with synthetic timetable recovery, service-delay caps, queue-preserving alternatives, independent enumeration, stress replay and a CI execution entry. It reuses the existing LP/IP worker.

- Three further [prompt tutorials](tutorials/agentic/README.md): surrogate observation reuse and oscillator calibration, LP/IP relaxation and binary choices, and SQP multistart/backend checks. The driver verifies artifacts and independent numerical checks, with an explicit exception for the deliberately uncertified infeasibility claim. `build --chapter` selects the needed workers. A CI matrix builds and executes all three with real workers on current stable Rust, preserving plain diagnostic output and result artifacts.

- [Five prompt-driven tutorials](tutorials/agentic/README.md) cover trebuchet
  design, production policies, energy sizing, curve fitting and GTOC1 route
  screening. Each chapter has a copyable prompt, a walkthrough with a
  measured pilot result and a follow-up prompt. `tutorials/agentic/run.py`
  builds the workers (the optional application workers of four fcmaes-rust
  tutorials, the curve-fit examples of fcmaes-rust and SQP-craft, the
  LP-IP-craft worker) and runs the pilots through `optimization-run`,
  checking worker payload schemas, the job and result schemas, accounting
  and evidence, and keeping every spec, result and figure.

- `docs/optimization-systems-for-ai-agents.md`: fcmaes & craft compared with
  GEMSEO, libEnsemble, Optees, Optuna/optuna-mcp, BO-MCP, cuOpt, Frontier,
  Dakota and smaller agent-facing projects. It covers a systems table, a
  capability matrix, strengths on both sides, tool selection for SpOC4
  Challenge 2, application areas and a benchmark plan, with pinned source
  revisions. It reviews documentation and source, is prepared for the
  maintainer, and runs no benchmarks. Linked from the README, the reference
  index, the landing page and `llms.txt` (catalog key `comparison`).

### Changed

- The [systems comparison](docs/optimization-systems-for-ai-agents.md) has a
  26 October update for experiment-craft's predeclared solver comparisons,
  pause, backup and restore, node inventory and local dashboard, and the
  landing-page catalog describes its comparisons.
- The README, the landing page and its catalog, and the
  [systems comparison](docs/optimization-systems-for-ai-agents.md) include
  [experiment-craft](https://github.com/dietmarwo/experiment-craft), which
  runs reproducible campaigns of these jobs. The comparison's 25 October
  update also describes the explicit SSH placement and marks multi-node
  execution as partial.
- The runner's launch path is split into private modules: admission (the
  slot ledger), supervision (process group, bounded logs, stop and deadline
  handling) and the execution lifecycle, with worker invocation, result
  validation and the native manifest in an optimization adapter. Locks,
  conservative reservations, request identity, the job, worker and result
  contracts and the CLI and MCP tools are unchanged.

- The landing page catalog and `docs/discovery` record fcmaes-rust 0.2.1
  (PyPI and crates.io, 23 October 2026) after installing it from both
  registries, and every registry version was rechecked that day.
- README badges as in fcmaes-rust: pure-Rust runner, crates.io, docs.rs, MCP over stdio,
  Linux, the ecosystem overview and the AI agent guide.
- The landing page catalog and `docs/discovery` record the October 2026
  releases after installing each package from its registry: fcmaes 2.1.0,
  fcmaes-rust/`fcmaes-core` 0.2.0, lp-ip-craft 0.29.0 and sqp-craft 0.17.0
  (PyPI and crates.io), and these crates 0.3.0. The LP-IP-craft, SQP-craft
  and optimization-jobs cards link their registry pages.

### Fixed

- A failure to read the boot ID right after a worker started returned before
  the worker was stopped. It now takes the path of a failed process record:
  the worker group is killed and reaped, and its slots stay reserved unless
  the group is verifiably gone.
- A launcher waited until its worker's output pipes closed, so a process that
  left the worker's process group (`setsid`) and kept them open held the job
  in `running` with its slots reserved, and cancellation had no effect. Two
  seconds after the group stopped, the launcher now finishes the attempt.

## [0.3.0] - 2026-10-22

The first release on crates.io: `cargo install optimization-runner --locked`
installs `optimization-run` and `optimization-mcp`, and worker crates can
depend on `optimization-job-api = "0.3"`. The solver workers still pin this
repository through git. Envelope `optimization.job/0.1`, result contract
`optimization.result/0.2` and worker protocol `optimization.worker/0.2` are
unchanged from 0.2.0.

### Added

Discovery (October 2026):

- An ecosystem landing page for the five repositories (`site/`), built and
  validated by `scripts/build_site.py` (standard library only, no network)
  into `target/site`. One catalog, `site/catalog.json`, feeds the project
  cards, the JSON-LD, `llms.txt` and the sitemap. The workflow
  `Ecosystem discovery site` builds a preview on every pull request and
  deploys to GitHub Pages only when Pages uses GitHub Actions and the
  repository variable `PUBLISH_ECOSYSTEM_SITE` is `true`.
- `docs/discovery/`: the publication checklist, a release-first plan,
  directory submission drafts (proposals, not listings) and a reference
  index that separates the one verified third-party integration (the
  OptunaHub fcmaes sampler) from maintainer evidence. An issue form collects
  independent evaluations.
- The README and both crate READMEs link the overview and the shared agent
  guide; both crates set `homepage`. The runner's README carries the MCP
  Registry ownership line `mcp-name: io.github.dietmarwo/optimization-jobs`
  for a future listing and installs from a source checkout.
- The README opens with a banner (`docs/images/optimization-jobs.png`).

Findings of the rereview of agent workflows (October 2026):

- `ai-context.md` (and the copy `get_guide` serves): the Pareto rows call
  scalarization results candidates (R5). They cover ε-constraint ties (with
  a counterexample), supported versus unsupported points of weighted sums,
  degenerate faces, first-order points of a scalarized NLP versus Pareto
  optimality, and the dominance filtering and per-point evidence to report.
- The shared harness checks that each worker's schema and the worker agree
  when an optional top-level payload field is `null`. SQP-craft's schemas
  rejected a `null` the worker accepts (R4). The guide states the
  convention.

Findings of the October 2026 review of agent discovery:

- `ai-context.md`, the entry point for AI agents, reworked:
  - The chooser asks for the wanted output (one solution, a Pareto front,
    diverse solutions) and the guarantee before the structure, so a smooth
    bi-objective problem is no longer routed to a single SQP solve (F07).
    Linear and smooth Pareto fronts can be computed as weighted-sum or
    ε-constraint series of LP or SQP solves.
  - A table routes requests outside the toolbox (QP/MIQP, conic, large
    sparse NLP, MINLP with proofs, combinatorial structure, ask/tell,
    stochastic simulation, several machines, pause and resume) (F14).
  - A checklist for passing points from fcmaes to SQP (F15).
  - What to do when no registered worker or model fits.
  - The scalar `feasible` claim checks the declared constraints only, not
    penalties inside the objective (F08).
  - A section on large machines: the host report, memory per task, one
    owner per level of parallelism, the width of each surface and
    candidate layouts for 64 slots (F05, F09).
  - The MCP-only workflow from `describe_worker` examples through
    `put_input` to `validate_job`, with `get_guide` and `put_input` in the
    tools table.
- `AGENTS.md`, a short entry point for coding agents (F06).
- MCP `put_input` (F02): an MCP-only client stores the input files of a job,
  such as a new LP model, as `content` (UTF-8 text), `content_base64` or
  `from_artifact` (a file of an existing job), in the node's
  content-addressed store `NODE/mcp/inputs/<sha256>`, and gets `file`,
  `sha256`, `bytes` and `input_dir` for the job. Stored inputs share the
  directory, so one job can use several. At most 64 MiB per input; the new
  option `--input-store-bytes` (1 GiB) bounds the store, with the new tool
  error `input_store_full`; a starting server removes files unused for 7
  days.
- MCP `get_guide`: `ai-context.md`, whole or one section by heading, for
  clients that cannot read the repository. The crate carries a copy
  (`crates/optimization-runner/guide/ai-context.md`, kept identical by a
  test). The server instructions send agents without a chosen solver or
  profile there first.
- `node doctor` reports the host (F04): online, affinity and usable CPUs,
  the cgroup CPU quota and memory limit (v1 or v2), physical cores, NUMA
  nodes, total, available and usable memory, with `null` for what is
  unavailable, and `warnings`, such as a capacity above the usable CPUs.
  `node init --capacity N` prints the same warning. MCP `describe_node`
  includes both.
- The discovery convention (F01): a worker's `describe` lists
  `payload_schemas` (a strict JSON Schema per profile), `input_schemas` and
  runnable `examples`, documented in the guide's "Discovery for agents".
  The shared harness checks it strictly for every real worker (F16):
  schemas and examples for every profile, examples and their inputs valid
  against them, every example a job that validates, runs and completes, and
  every payload of the shared scripts valid against its schema
  (`scripts/job-api/discovery.py`). `fake_worker.py` lists schemas and
  examples, so these checks and the MCP-only flow (`describe_worker`,
  `put_input`, `validate_job`, `submit_job`, `wait_job`, `get_result`) run
  without real workers; CI runs that flow for every profile of each real
  worker. The mixed-node CI job fails until the three workers list these
  keys on their `main`.

Earlier additions:

- Worker-declared artifacts (prerequisites of `fcmaes.surrogate/1`, #5):
  - `artifact::declare` lets a task declare extra files of its attempt, such
    as an evaluation log (`records`: checked records) or a warm-start
    snapshot (`json`: replaced atomically). Declarations are checked records
    in `artifacts.jsonl`, so workers in other languages can write them;
    runners without this change ignore the file, so declaring workers run on
    them.
  - `jobs get` lists the artifacts with format and size (`artifact_index`)
    while the job runs. `jobs artifact` reads them while the job runs too:
    whole up to 1 MiB, or with `--offset`/`--limit` a page of complete,
    checked records. New codes `unknown_artifact` and `artifact_too_large`.
  - The sealed manifest lists every declared file that exists in
    `artifacts`; `runner.artifact_index` records format, size, SHA-256, task
    and description (the result schema 0.2 describes it as an optional
    runner property), and a whole read after the end checks the file against
    it. Problems with declarations go to `runner.artifact_errors` and never
    fail a job.
  - MCP `get_artifact` takes `offset` and `limit`; `get_result` summaries
    include the artifact index. The guide documents how a later job takes an
    artifact as input (`input_dir` set to the earlier job's directory).
- `optimization-mcp`, an MCP server over stdio for one node, as a second
  binary of `optimization-runner`, so `cargo build -p optimization-runner`
  builds it in every worker repository (#2). Fifteen tools serve the guide,
  describe the node and its workers, store input files, validate, submit,
  wait for, cancel, kill and repair jobs, and read their events, artifacts
  and results (a summary by default). Each
  tool drives the `optimization-run` command line. The server is dual-era:
  MCP 2026-07-28 statelessly, with `server/discover` and the Tasks extension
  (`submit_job` returns a task that completes with the job's result, task
  notifications through `subscriptions/listen`), and 2025-11-25 to
  2024-11-05 after `initialize`. Jobs run in a session of their own (or as
  systemd user units with `--launch systemd`) and outlive the server; task
  IDs are stored in the node root and survive a restart. The server
  registers no workers and never changes the node.
- `ai-context.md` for agents that run optimization through the runner or the
  MCP server, and the guide's "Choosing a worker and profile" routing table
  (#5). It is now the entry point for any AI that wants to optimize
  something: choosing among fast-cma-es, fcmaes-rust, LP-IP-craft and
  SQP-craft, library or job, installation of each (registries and source),
  a node with all three workers, the job API from the shell, the MCP server,
  and pointers to the detailed documentation.
- The shared harness runs `fcmaes.surrogate/1` when the fcmaes worker offers
  it: claims and evidence, identical results for 2 and 4 inner threads, and,
  with a worker that declares its files, the log in pages and a warm start
  from the snapshot artifact (#5).
- `scripts/job-api/test_mcp.py` tests the MCP server. `fake_worker.py`: mode
  `complete` takes an optional delay (`seconds`); mode `artifacts` declares
  and writes artifacts.
- Release workflow `publish-crates.yml` and `RELEASING.md`: a `v*` tag that
  matches the crate version validates both crates and publishes them to
  crates.io through Trusted Publishing once the repository variable
  `CRATES_IO_TRUSTED_PUBLISHING` is `true`. The crates carry the metadata
  crates.io needs. The README describes installation from source.

### Changed

- crates.io and docs.rs pages: both crates' rustdoc front page is their
  README; `optimization-job-api` links its API documentation on docs.rs (the
  runner keeps the guide) and is categorized under science and mathematics
  instead of API bindings; rustdoc references to `docs/job-api.md` are
  links to the guide's sections.
- CI: the mixed node with this checkout's SDK re-resolves the workers'
  lockfile entries, so a version bump of the shared crates (0.3.0) is
  tested too; before, Cargo ignored a patch whose version differed from the
  locked one.
- `publish-crates.yml`: while Trusted Publishing is not enabled
  (`CRATES_IO_TRUSTED_PUBLISHING`), a tag publishes the two crates with the
  secret `CARGO_REGISTRY_TOKEN`, the API crate first and skipping versions
  already on crates.io, so the first release needs no local toolchain.
  `RELEASING.md` describes the token and its removal afterwards.
- The shared guide's installation section names the registry releases of
  October 2026 (fcmaes 2.1.0, fcmaes-rust and `fcmaes-core` 0.2.0,
  LP-IP-craft 0.29.0, SQP-craft 0.17.0, these crates 0.3.0), which contain
  the MODE fixes and the exact Pareto archives.
- `RELEASING.md`: the tag command reads the version from the runner's
  manifest instead of a hard-coded number, and a section covers discovery
  after a release.
- `workers add` accepts a `describe` output of up to 1 MiB (was 64 KiB): payload
  schemas and examples make it long.
- The shared job API moved here from fcmaes-rust, LP-IP-craft and SQP-craft,
  which carried identical copies (#1): `optimization-job-api` and
  `optimization-runner` 0.2.0 with their tests, the guide, the plan, the
  JSON Schemas and the shared scripts. No API, protocol or behavior change.
- The shared scripts take the runner and the workers from `JOB_API_TARGET`
  and the tutorial jobs from `JOB_API_TUTORIALS`, so worker repositories run
  them from Cargo's checkout of this repository.
- `artifact::page` streams the file once (#6): records before the page are
  only counted, and only the page's records are parsed and checked. On a
  99 MB trace of 150,000 records a page took 31 ms instead of 240 ms and
  3 MB instead of 108 MB of memory. A record counts once its line is
  complete; a whole envelope still missing its newline is no longer counted.
- CI: the mixed node also builds the three workers with their shared
  dependencies patched to this checkout (`sdk_source.py` checks which one was
  used), next to their pinned revisions, and runs weekly.

### Fixed

Findings of the October 2026 review (#4):

- Cancellation escalates only. `jobs cancel`, the launcher's timeout and its
  signal handler write `cancel.request` under `cancel.lock`; before, a
  graceful request that read the marker first could replace a concurrent
  immediate one (and the timeout marker a concurrent cancellation).
- `Outcome::check` rejects inconsistent objective bounds: `primal` must be
  the objective of the returned feasible point, and a `dual` bound must not
  lie beyond it by more than `BOUND_TOLERANCE` (relative 1e-6). New
  `ObjectiveBounds::ordered` and `objectives_agree` let workers decide the
  same way before they publish a bound. The shared outcome cases mark rules
  the JSON Schema cannot express with `schema_valid`.
- Legacy `fcmaes.job/0.1` validation caps population x dimension at 1e7
  (`legacy::MAX_POPULATION_CELLS`); before, a one-evaluation DE job with
  dimension 10000 and population 1000000 passed validation and would have
  allocated 80 GB per population table.
- `optimization-mcp` limits messages to 64 MiB, requests in flight to 64
  (32 of them waiting) and concurrent validations to 4, and copies the input
  files of an inline job only for an otherwise valid envelope.
- The process-inspecting tests map PIDs through `NSpid`, so they pass where
  /proc belongs to an enclosing PID namespace; CI runs them in one.

Earlier fixes:

- `process::bounded_command_until` kills the command's process group while
  the exited leader is still a zombie, so a reused PID can no longer make it
  kill an unrelated process group.
- The runner reads a job file once, so `submitted.json` always records the
  content it validated.
- Documentation: the runner's build also makes `optimization-mcp`, and the
  Markdown files agree with the code (#3).

## [0.2.0] - 2026-10-19

Developed in fcmaes-rust (#9) and synchronized into LP-IP-craft and
SQP-craft.

- Result contract `optimization.result/0.2`: each outcome separates
  `termination`, `claim` and `evidence` (`claimed`, `rechecked` with the
  recomputed `checks`, `certified`), with refutations (`evidence.refuted`
  and its verdict), objective bounds and the `infeasible`, `unbounded`,
  `infeasible_or_unbounded`, `locally_infeasible` and `certified_optimum`
  claims; 0.1 manifests stay readable.
- Worker protocol `optimization.worker/0.2`; the runner accepts 0.1 and 0.2
  workers, and a 0.1 runner rejects 0.2 workers at registration.
- Coded runner errors (`{"error":{"code","message","retryable"}}`) and JSON
  Schemas of the job envelope and the result manifest.
- See the [plan](docs/job-api/PLAN.md) for the history since 0.1.0.

## [0.1.1] - 2026-10-19

The three repositories' copies of the shared crates brought together
(fcmaes-rust #8): a worker that writes an invalid journal record no longer
leaves its job `running` (the attempt is sealed `failed` with
`runner.journal_error`); staging under the node root, so a `noexec` `TMPDIR`
works; a signal during validation stops the validator; an append after a
torn journal tail no longer destroys earlier records; finished jobs are not
flagged after a reboot; `./model.json` is a valid input path; and the repair
of a job whose launcher died while queued.

## [0.1.0] - 2026-10-18

The shared agent job API, first in fcmaes-rust (#5): the versioned
`optimization.job/0.1` envelope, the worker SDK, checked journals and input
hashing (`optimization-job-api`), and the runner `optimization-run`
(`optimization-runner`) with CPU-slot admission
(`outer_workers * inner_threads <= cpu_slots`), staging of hashed inputs and
the worker binary, idempotent request keys, cancellation, deadlines and
conservative recovery from lost processes.

Repository: https://github.com/dietmarwo/optimization-jobs
