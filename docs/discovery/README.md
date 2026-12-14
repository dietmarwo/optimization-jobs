# Publishing the optimization ecosystem's discovery entry points

The public entry point is **Optimization tools for AI agents — fcmaes & craft**,
at <https://dietmarwo.github.io/optimization-jobs/> after Pages is enabled and
deployed. The existing [ai-context.md](../../ai-context.md) remains the canonical
solver-selection and operating guide, including the copy returned by MCP
`get_guide`. The landing page is a short route into it, not another API manual.

**Priority: release before outreach.** Follow the
[release-first sequence](release-first.md) before contacting the author of
the OptunaHub integration or asking others to try the ecosystem. It lists the registry inventory, release
gates and the compatibility example to prepare.

## What is in the repositories

- Prominent links in both fcmaes repository READMEs, their registry README
  sources, and the LP-IP-craft and SQP-craft READMEs.
- A static, accessible page with concrete problem classes, installation
  availability, constraints, tutorial links and a third-party reference.
- One [catalog](../../site/catalog.json) for the project cards, including
  CRN-craft and CFD-craft with links to their existing source integrations,
  JSON-LD source-code metadata, downloadable JSON, and `llms.txt` navigation.
- Package URL metadata and keywords, plus links in published-crate README
  sources. These become public registry metadata on the next release.
- [Directory submission text](directory-submissions.md), an
  [evidence index](references.md), and an issue form for independent evaluations.

No package, directory listing or independent benchmark is created merely by
merging these files. The sections below distinguish local preparation from
the remaining public actions. Search engines and agents may discover these
links; indexing and selection are not guaranteed. `llms.txt` is an optional
navigation aid, not a universal agent-discovery standard.

## 1. Deploy the landing page before advertising its URL

Build locally with Python 3.11 or newer; this requires no external packages:

```sh
python3 scripts/build_site.py
python3 -m http.server 8000 --directory target/site
```

Open `http://localhost:8000/`. The build validates the catalog, HTML anchors,
local resources, canonical URL and structured project list. It produces
`index.html`, `style.css`, `catalog.json`, `llms.txt`, `sitemap.xml` and
`.nojekyll`. It does not call the network or rewrite the agent guide.

Deployment sequence:

1. The `Ecosystem discovery site` workflow builds a downloadable preview
   (artifact `ecosystem-site-preview`) on pull requests and on main.
2. In this repository's **Settings → Pages**, select **GitHub Actions** as
   the publishing source. In **Settings → Secrets and variables → Actions →
   Variables**, set `PUBLISH_ECOSYSTEM_SITE` to `true`.
3. Run `Ecosystem discovery site` on `main` from Actions. The workflow deploys
   through `github-pages`; future changes to the site sources deploy on main.
4. Verify the public homepage, `/catalog.json`, `/llms.txt` and `/sitemap.xml`
   under `/optimization-jobs/`. Check the guide and three job tutorials.
   Check the CRN-craft and CFD-craft cards and their simulator-owned guides too.
5. The sibling READMEs and package metadata already link the overview; the
   direct GitHub guide links next to it work while deployment is pending.

Forks build previews but do not deploy automatically. To host a fork, update
the catalog URL, repository links and deployment repository guard first.
For a custom domain, also change the canonical URL in the catalog and configure
Pages DNS. Generated output belongs in `target/site`, not in git.

The sitemap lists this page; submit it to a search engine's webmaster console
only after the page is live, if desired. A `robots.txt` in a project subdirectory
would not control the domain's crawlers, so this site does not pretend to supply
one. Follow GitHub's [custom-workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

## 2. Set GitHub About fields and topics

These are repository settings; a commit cannot change them. Use each
entry's `summary` and `topics` in [site/catalog.json](../../site/catalog.json).
Use the existing project documentation homepage for the two fcmaes repositories;
use the ecosystem URL for optimization-jobs and its project anchors for the two
craft repositories. For example, after deployment:

```sh
gh repo edit dietmarwo/optimization-jobs \
  --description 'Durable optimization jobs for AI agents: local Rust runner, worker SDK and MCP server with a shared CPU budget.' \
  --homepage https://dietmarwo.github.io/optimization-jobs/ \
  --add-topic optimization --add-topic mcp --add-topic mcp-server \
  --add-topic ai-agents --add-topic rust --add-topic job-scheduler \
  --add-topic parallel-computing --add-topic operations-research
```

Apply the corresponding catalog entry to each sibling. Keep useful existing
topics; `--add-topic` adds rather than replaces. GitHub permits 20 topics, so
review the combined set first. Spell out *linear programming*, *nonlinear
optimization* and *black-box optimization* in descriptions; `NLP` alone is
ambiguous in an AI search. The word “jobs” alone can also mean employment.

| Repository | Homepage setting |
| --- | --- |
| fast-cma-es | https://dietmarwo.github.io/fast-cma-es/ |
| fcmaes-rust | https://dietmarwo.github.io/fcmaes-rust/ |
| LP-IP-craft | https://dietmarwo.github.io/optimization-jobs/#LP-IP-craft |
| SQP-craft | https://dietmarwo.github.io/optimization-jobs/#SQP-craft |
| optimization-jobs | https://dietmarwo.github.io/optimization-jobs/ |

## 3. Release accurate package metadata

Availability recorded in the catalog on 2026-10-23, after installing each
package from its registry (fcmaes-rust 0.2.1 on 2026-10-23, the others on
2026-10-22; all versions rechecked against the registry APIs on
2026-10-23). The optimization-jobs row was updated on 2026-11-15:
`optimization-runner` 0.4.1 was installed from crates.io, and a new crate was
built against `optimization-job-api` 0.4.1. The SQP-craft, LP-IP-craft and
fcmaes-rust rows were updated on 2026-11-16 after their releases of that day:
`sqp-craft` 0.20.0 and `lp-ip-craft` 0.30.0 were installed from PyPI and run
(the opt-in step safeguard and the MIP gap stop), and a new crate was built
against `fcmaes-core` 0.3.0 and stopped a BiteOpt run with `optimize_until`.
On 2026-11-16 every published package of the
catalog was rechecked against the registry APIs, and the CFD-craft card gained
`cfd-craft` on PyPI and `cfd-craft` and `cfd-craft-cli` on crates.io
(0.2.0, published since 0.1.0). The fast-cma-es and fcmaes-rust rows were
updated on 2026-11-20 after their releases of that day: `fcmaes` 2.2.0 and
`fcmaes-rust` 0.4.0 were installed from PyPI into a clean environment and
ran jSO (both) and CMA-ES with `repair_z` (`fcmaes`), and a new crate was
built against `fcmaes-core` 0.4.0 from crates.io and ran jSO. The
optimization-jobs row followed the same day: `cargo install optimization-runner
--version 0.5.0 --locked` installed both binaries, `jobs progress` is present,
the MCP server answered `initialize`, `tools/list` (15 tools) and
`get_guide` with the current guide, and a new crate was built against
`optimization-job-api` 0.5.0. The fast-cma-es, fcmaes-rust, LP-IP-craft and
SQP-craft rows were updated on 2026-11-27 after their releases of that day:
`fcmaes` 2.3.0, `fcmaes-rust` 0.5.0, `lp-ip-craft` 0.33.0 and `sqp-craft`
0.21.0 were installed from PyPI into one clean environment and ran CMA-ES and
CR-FM-NES within the budget (`fcmaes`), CR-FM-NES with population 31
(`fcmaes-rust`), the decimal-data MIP `15x + 0.1y = 29.8` (`lp-ip-craft`) and
the README example (`sqp-craft`); a new crate built against `fcmaes-core`
0.5.0, `lp-ip-craft` and `lp-ip-craft-native` 0.33.0 and `sqp-craft`,
`sqp-craft-solver` and `sqp-craft-clarabel` 0.21.0 from crates.io ran their
README examples. The fast-cma-es, fcmaes-rust and LP-IP-craft rows were
updated on 2026-12-14 after `fcmaes` 2.4.0 and `fcmaes-rust` 0.6.0 of that
day and `lp-ip-craft` 0.35.0 of 11 December: `fcmaes` 2.4.0, `fcmaes-rust`
0.6.0, `lp-ip-craft` 0.35.0 and `sqp-craft` 0.21.0 were installed from PyPI
into one clean CPython 3.12 environment and ran CMA-ES with
`hansen_reference` (`fcmaes`, `fcmaes-rust`) and the README example
(`lp-ip-craft`); all four also installed from wheels on CPython 3.14. A new
crate built against `fcmaes-core` 0.6.0 and `lp-ip-craft` and
`lp-ip-craft-native` 0.35.0 from crates.io ran the `fcmaes-core` README
example, CMA-ES with `hansen_reference` and the native solve example:

| Repository | Published | Still source-only |
| --- | --- | --- |
| fast-cma-es | PyPI `fcmaes` 2.4.0 | Changes after its latest release |
| fcmaes-rust | crates.io `fcmaes-core`, PyPI `fcmaes-rust` 0.6.0 | Job worker, surrogate and other internal crates |
| LP-IP-craft | PyPI `lp-ip-craft`, crates.io `lp-ip-craft`, `lp-ip-craft-native` 0.35.0 | Job worker |
| SQP-craft | PyPI `sqp-craft`, crates.io `sqp-craft`, `-parallel`, `-activeset`, `-clarabel`, `-solver` 0.21.0 | Job worker |
| optimization-jobs | crates.io `optimization-job-api`, `optimization-runner` 0.6.0 | — |

Use each repository's `RELEASING.md` and existing tested release workflows.
On 2026-11-28, before the release, the 0.6.0 source archives were installed
locally with the matching SDK archive. From a separate working directory, the
installed runner initialized a node and MCP Inspector 2.17.0 verified all
three skills. The optimization-jobs row was updated the same day after the
release: `cargo install optimization-runner --version 0.6.0 --locked`
installed both binaries from crates.io. From an empty working directory the
MCP server answered `server/discover` (2026-07-28 and the four handshake
revisions; Resources, Skills and Tasks), `tools/list` (16 tools with the
public one-hour hint; output schemas on `put_input`, `get_job` and
`wait_job`) and `skills/list` (three skills). All ten skill files matched
their listed sizes and SHA-256 digests. After `initialize` under 2025-11-25
it listed the same 16 tools without output schemas, and `get_guide` returned
the guide of the `v0.6.0` tag. A new crate was built against
`optimization-job-api` 0.6.0, and docs.rs built both crates. The published
versions in the table above are registry observations.

The discovery changes touched no package version, release tag, dependency pin,
publication permission or solver behavior. Do not mark a package published just
because a workflow or crates.io URL exists in a README.

For the next release, inspect the built wheel's metadata/README and Cargo package
README, then check the rendered PyPI/crates.io pages, documentation URLs and
examples after publication. Update the catalog's availability fields and
`availability_checked` date only after verifying real package installation.
Core libraries and source-only workers must remain distinguishable.

## 4. Prepare directory entries and genuine independent evidence

The [submission pack](directory-submissions.md) contains concise text and the
remaining eligibility checks for the MCP Registry and Rust directories. It does
not claim those entries have been accepted. Read each directory's current rules
before sending a contribution; avoid duplicate or irrelevant listings.

The [reference index](references.md) records one verified outside integration,
its author, scope and limits. Add further references only after reading the
actual work. A maintainer-written post on another host is still maintainer
evidence. A package page is distribution evidence, not independent evaluation.

For useful external reproductions, provide a pinned revision, one command to run,
input provenance, raw results including failures, and the baseline's exact
configuration. The repository's `Independent evaluation or integration` issue
form captures these details. Do not ask for a predetermined favorable result.

## Maintenance and discovery checks

Keep the catalog aligned with the live READMEs and agent guides when package
availability or capabilities change. Do not copy benchmark rankings into the
landing page. API schema/model/resource details come from runtime discovery.

After deployment and after major releases, record results for neutral queries
such as `parallel black-box optimization Python`, `Rust nonlinear optimization`,
`MCP mathematical optimization jobs` and `mixed integer optimization Rust`.
Use a fresh search context without project names; then repeat with names as a
control. Record engine, date, query, result positions and URLs. A missed result
in one query is not evidence that a repository is globally unindexed. The
useful outcome is discoverability plus successful installation and problem
matching, not just a higher keyword count.

The [simulator tutorial catalog](../../tutorials/simulators/README.md) links eight executable CRN/CFD/campaign lessons with per-repository numerical ownership. Its [JSON index](../../tutorials/simulators/catalog.json) is separate from worker discovery; catalog inclusion does not register a new worker model.
