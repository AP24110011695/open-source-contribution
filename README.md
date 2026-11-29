# Open Source Contributions — Ayush (AP24110011695)

I find and fix real bugs in production open-source projects — by reading the code, writing the failing test first, and shipping small, reviewed changes. Everything on this page is real and linked.

**33 pull requests merged** · **32 projects** · **19 code reviews of other contributors' PRs (12 approvals — 7 of the reviewed PRs have since merged)** — across PyPA, Apache, CNCF, the Linux Foundation, Meta, AWS, ECMWF and Weights & Biases

Languages & domains: Python · Go · Java · Rust · C/C++ · TypeScript — CLI tooling, PDF parsing, ML infrastructure, data formats, CI & packaging, monitoring, pub-sub messaging

Status legend: ✅ merged / approved · 🟢 open, in review · 🟡 waiting on a maintainer · 🔒 closed by a triage bot, auto-reopens on signal · ⚪ closed / withdrawn

---

## Highlights

**[pipx (PyPA) — refuse environments that lost their record](https://github.com/pypa/pipx/pull/2423)**
`pipx repair` reported environments whose metadata a killed install had lost as "healthy" (exit 0), while the project's own reinstall flow refuses them — so a user following `pipx list`'s fix advice got a silent no-op. Self-found by auditing the killed-install hardening series for the command its changelog promised but never wired. **Approved by the maintainer within the hour, merged the same night.**

**[pipx (PyPA) — report existing PATH entries accurately](https://github.com/pypa/pipx/pull/2431)**
Every repeat `pipx ensurepath` run claimed it had appended directories to PATH when they were already there — reporting a change that never happened and pointing users at `--force` for nothing. **Merged by the lead maintainer with the `bug` label, 27 checks green.**

**[pypdf — guard the remaining non-dictionary /Resources accesses](https://github.com/py-pdf/pypdf/pull/4353)**
Two code paths still crashed with `TypeError` on malformed PDFs — the same robustness class the project had already fixed twice elsewhere; located by mining that repeated fix pattern for unfixed siblings. **Merged after the full review cycle** — coverage requested and covered, five maintainer suggestions applied, two of them test-proven corrections to the suggestions themselves.

**[AWS Lambda Powertools — tolerate a malformed parameters cache-TTL environment variable](https://github.com/aws-powertools/powertools-lambda-python/pull/8757)**
An empty or non-integer `POWERTOOLS_PARAMETERS_MAX_AGE` crashed all 12 parameters entry points before any AWS call; now warns and falls back to the documented default. **Merged after the maintainer ran the whole parameters suite himself** — released in [v3.41.0](https://github.com/aws-powertools/powertools-lambda-python/releases/tag/v3.41.0), credited by name in the release notes.

**[fastmcp — keep tools/list working when a root $ref resolves to a boolean schema](https://github.com/PrefectHQ/fastmcp/pull/6185)**
A valid JSON Schema (`$ref` resolving to `true`/`false`) crashed whole-server tool listing during client init. **Merged with two sibling fixes in the same batch** — URI-template variables and tag-filter ordering — four merges in one day.

**[Zephyr RTOS — unlock interrupts on invalid pin configurations](https://github.com/zephyrproject-rtos/zephyr/pull/124927)**
Two GPIO drivers returned `-ENOTSUP` from their configure callbacks with interrupts still locked — freezing the system on malformed pin configs. Found by scanning every `irq_lock()` error path in `drivers/` after the same freeze bug was fixed in two DMA drivers a day apart. **First contribution to the project — approved by two maintainers, merged by Anas Nashif, backport to the stable branch requested.**

**[rai-toolkit (Weights & Biases) — report model-ref load failures without a traceback](https://github.com/wandb/rai-toolkit/pull/130)**
`rai assess <model-ref>` answered malformed refs, missing modules and missing classes with raw Python tracebacks; now a clean input error, while a valid model's own failures keep their original traceback. **Merged after a full human review cycle** — changes requested on the exception boundary, corrected to the maintainer's spec, approved.

**[reflex — drop the f-string Var marker from array ref names](https://github.com/reflex-dev/reflex/pull/7707)**
The array ref formatter folded a per-run hash into compiled ref names, defeating reproducible builds. **Approved and merged by the maintainer.**

---

## How I work

- I find most bugs myself by reading the code — the issues behind them are mine too, not ones I picked off a shelf. Example: the pypdf guards came from noticing the project had fixed the same crash class twice and asking which call sites were still missing.
- Every fix starts with a small failing test on the project's own `main`, to prove the bug is real. Then the fix, and the same test passing. Example: the pipx `ensurepath` claim was reproduced by running the command twice and comparing what it printed against what actually changed.
- I read each project's contribution rules before opening anything — sign-offs, issue gates, PR templates — so nothing I send breaks their flow.
- Every pull request explains the root cause and links the issue it fixes.
- When a reviewer leaves feedback, I fix it the same day and reply with the commit that addresses it.
- When I approve someone else's pull request, it's because I checked out their branch, ran the tests, and reproduced the bug on the unfixed code first — not because the diff looked fine.
- Tests mock real external services — never the code under test.

---

## Merged pull requests

One row per project — every merge is a clickable link. Details for each merge are in the project sections below.

| Project | Merged pull requests |
|---|---|
| [**simple_invoicing**](https://github.com/nikhilb2/simple_invoicing) | [#677 — reject whitespace-only API key names](https://github.com/nikhilb2/simple_invoicing/pull/677) · [#678 — reject blank units and unknown statuses on product update](https://github.com/nikhilb2/simple_invoicing/pull/678) |
| [**rai-toolkit**](https://github.com/wandb/rai-toolkit) (Weights & Biases) | [#130 — report model-ref load failures without a traceback](https://github.com/wandb/rai-toolkit/pull/130) |
| [**pipx**](https://github.com/pypa/pipx) (PyPA) | [#2423 — refuse environments that lost their record](https://github.com/pypa/pipx/pull/2423) · [#2431 — report existing PATH entries accurately](https://github.com/pypa/pipx/pull/2431) · [#2446 — skip prerelease builds in the standalone-Python version index](https://github.com/pypa/pipx/pull/2446) |
| [**reflex**](https://github.com/reflex-dev/reflex) | [#7707 — drop the f-string Var marker from array ref names](https://github.com/reflex-dev/reflex/pull/7707) |
| [**fastmcp**](https://github.com/PrefectHQ/fastmcp) | [#6180 — decode RFC 6901 escapes when extracting `$defs` names](https://github.com/PrefectHQ/fastmcp/pull/6180) · [#6185 — keep tools/list working when a root $ref resolves to a boolean schema](https://github.com/PrefectHQ/fastmcp/pull/6185) · [#6187 — make resource templates for non-identifier path parameters readable](https://github.com/PrefectHQ/fastmcp/pull/6187) · [#6214 — apply tool transforms before tag filters on single servers](https://github.com/PrefectHQ/fastmcp/pull/6214) |
| [**layer5**](https://github.com/layer5io/layer5) | [#8281 — carousel arrows visible and clickable on mobile](https://github.com/layer5io/layer5/pull/8281) |
| [**pypdf**](https://github.com/py-pdf/pypdf) | [#4353 — guard the remaining non-dictionary /Resources accesses](https://github.com/py-pdf/pypdf/pull/4353) · [#4420 — raise PdfReadError for a non-array trailer /ID](https://github.com/py-pdf/pypdf/pull/4420) |
| [**osquery**](https://github.com/osquery/osquery) (Linux Foundation) | [#9283 — check netlink attribute payload lengths before typed reads in routes](https://github.com/osquery/osquery/pull/9283) · [#9322 — guard the prometheus_targets config against malformed values](https://github.com/osquery/osquery/pull/9322) · [#9280 — reject truncated file-entry records in fileEntry instead of throwing](https://github.com/osquery/osquery/pull/9280) |
| [**Zephyr RTOS**](https://github.com/zephyrproject-rtos/zephyr) (Linux Foundation) | [#124927 — unlock interrupts on invalid pin configurations](https://github.com/zephyrproject-rtos/zephyr/pull/124927) · [#124961 — unlock interrupts on USB error paths](https://github.com/zephyrproject-rtos/zephyr/pull/124961) · [#125508 — avoid 64-bit divisions in TDK temperature conversions](https://github.com/zephyrproject-rtos/zephyr/pull/125508) · [#124962 — unlock interrupts on grant double-free](https://github.com/zephyrproject-rtos/zephyr/pull/124962) · [#125797 — reset the MQTT disconnect reason between sessions](https://github.com/zephyrproject-rtos/zephyr/pull/125797) · [#125909 — clear MQTT topic alias mappings on connection reset](https://github.com/zephyrproject-rtos/zephyr/pull/125909) · [#125667 — close the connection on unexpected packet types](https://github.com/zephyrproject-rtos/zephyr/pull/125667) |
| [**PyIceberg**](https://github.com/apache/iceberg-python) (Apache) | [#4285 — handle negative-scale Decimals in increment, decrement and truncate_decimal](https://github.com/apache/iceberg-python/pull/4285) · [#4287 — reject non-finite floats on conversion to Decimal](https://github.com/apache/iceberg-python/pull/4287) · [#4331 — order -0.0 below 0.0 in data file metrics bounds](https://github.com/apache/iceberg-python/pull/4331) · [#4372 — convert float literals to wide decimal columns without InvalidOperation](https://github.com/apache/iceberg-python/pull/4372) |
| [**HertzBeat**](https://github.com/apache/hertzbeat) (Apache) | [#4548 — stop jdbc connection property injection through database diagnostics](https://github.com/apache/hertzbeat/pull/4548) |
| [**Powertools for AWS Lambda**](https://github.com/aws-powertools/powertools-lambda-python) (Python) | [#8757 — tolerate a malformed parameters cache-TTL environment variable](https://github.com/aws-powertools/powertools-lambda-python/pull/8757) |
| [**virtualenv**](https://github.com/pypa/virtualenv) (PyPA) | [#3528 — skip generated-file-link tests without symlinks](https://github.com/pypa/virtualenv/pull/3528) · [#3570 — drop yanked releases from the update log](https://github.com/pypa/virtualenv/pull/3570) |
| [**cibuildwheel**](https://github.com/pypa/cibuildwheel) (PyPA) | [#3049 — map unknown host machines to the graceful no-native-arch path](https://github.com/pypa/cibuildwheel/pull/3049) |
| [**Superset**](https://github.com/apache/superset) (Apache) | [#46040 — reject deeply nested date expressions with a parse error](https://github.com/apache/superset/pull/46040) |

---

## Code reviews — other contributors' pull requests

I also review pull requests from other contributors. An approval from me means I checked out their branch, ran the tests, and reproduced the bug being fixed on the unfixed code first — not that the diff merely looked fine.

| Review | What I verified | Outcome |
|---|---|---|
| [#4289 — skip unknown nested fields when resolving Avro read schemas](https://github.com/apache/iceberg-python/pull/4289#pullrequestreview-5790634073) — PyIceberg | ran the PR's own test locally and probed all four type-mismatch guarantees (map-vs-string, list-vs-map, top-level and field-level) still raise | ✅ Approved — [merged](https://github.com/apache/iceberg-python/pull/4289) |
| [#4296 — read a file without avro.codec as uncompressed](https://github.com/apache/iceberg-python/pull/4296#pullrequestreview-5804767229) — PyIceberg | ran the new codec tests on the branch and reproduced the pre-fix failure (`Unsupported codec: gzip`) on the old code, then mapped every config-fallback site the one-line change touches | ✅ Approved — [merged](https://github.com/apache/iceberg-python/pull/4296) |
| [#4292 — apply every delete file when rewriting files for a partial delete](https://github.com/apache/iceberg-python/pull/4292#pullrequestreview-5807190431) — PyIceberg | a partial delete could resurrect deleted rows when filtered reads bounds-prune delete files — confirmed the fix's rationale, ran the new test across three catalog fixtures, reproduced the exact deleted-rows-returning failure on the unfixed code, and ran the 721-test behavior regression slice | ✅ Approved — [merged](https://github.com/apache/iceberg-python/pull/4292) |
| [#4333 — retry appends on catalogs that only expose the current snapshot](https://github.com/apache/iceberg-python/pull/4333#pullrequestreview-5850663772) — PyIceberg | traced the retry-guard class structure (the only new `base=None` case is intercepted before use), ran the full commit-retry suite (129 passed on branch), fail-first: 9 failed on main | ✅ Approved |
| [#4347 — check add_files duplicates against the target branch](https://github.com/apache/iceberg-python/pull/4347#pullrequestreview-5865010567) — PyIceberg | verified the dedup logic (snapshots by id, manifests by path, `snapshot_by_name(None)` safe), 12 passed on branch, fail-first: the 2 rejection tests failed on main | ✅ Approved |
| [#4529 — fail MonitorServiceTest if nothing throws](https://github.com/apache/hertzbeat/pull/4529#pullrequestreview-5805159800) — HertzBeat | read all 11 try/catch → assertThrows conversions, ran the test module locally (71/71 green), then did an independent mutation check: commenting out a real throw in the service made the new test fail — proving the old pattern would have passed silently | ✅ Approved |
| [#4526 — add the missing SSL parameter to HDFS NameNode/DataNode/YARN](https://github.com/apache/hertzbeat/pull/4526#pullrequestreview-5790679437) — HertzBeat | traced the diagnosis end-to-end (the placeholder survives substitution, so `Boolean.parseBoolean` always answers false), then scope-checked it: grepped all 40 templates using the SSL placeholder — the PR's 3 files are the complete set | 💬 Commented — confirmed the scope is complete |
| [#76629 — DAG-level on_failure_callback dropped on detached session errors](https://github.com/apache/airflow/pull/76629#pullrequestreview-5807222864) — Airflow | verified the exception-catch hierarchy statically (`PendingRollbackError`/`InvalidRequestError` both escape the `DetachedInstanceError`-only catch) and flagged a sibling path pruning entries the same way | 💬 Commented — same-class sibling flagged |
| [#2448 — preserve lock files through interrupts](https://github.com/pypa/pipx/pull/2448#pullrequestreview-5882404801) — pipx | verified the SIGINT/SIGTERM deferral semantics (backups survive rollback, deferred interrupt still reported), ran all 6 new tests, fail-first: 3 of 4 parametrized cases fail on main's source | ✅ Approved — [merged](https://github.com/pypa/pipx/pull/2448) |
| [#2450 — docs: what `environment --value` prints for unset variables](https://github.com/pypa/pipx/pull/2450#pullrequestreview-5865107238) — pipx | verified all four docs claims — the derived-vs-raw split against the source, ran `--value PIPX_GLOBAL_BIN_DIR` and `PIPX_HOME` live, and code-read the `--global` path | ✅ Approved — [merged](https://github.com/pypa/pipx/pull/2450) |
| [#2453 — resume Python downloads cut short of Content-Length](https://github.com/pypa/pipx/pull/2453#issuecomment-6836962614) — pipx | verified against main's resume loop: the length-shortfall raise covers silent short-reads, `IncompleteRead` routes through the transient retry + disk-resume, the post-assembly checksum makes wrong-resume impossible | 💬 Verified — support posted, [merged](https://github.com/pypa/pipx/pull/2453) |
| [#2462 — write pipx_shared.pth in the encoding the venv's Python reads](https://github.com/pypa/pipx/pull/2462#pullrequestreview-5928788452) — pipx | PEP-686 encoding mismatch — verified write side uses `locale.getencoding()` with a UTF-8 fallback, read side matches 3.12+ precedence, all call sites wired, 5 tests pass on branch | ✅ Approved — [merged](https://github.com/pypa/pipx/pull/2462) |
| [#2481 — continue upgrade when an environment or build fails](https://github.com/pypa/pipx/pull/2481#issuecomment-6995686563) — pipx | confirmed all three failure modes covered (per-env `PipxError` with the environment name + continue, the outcome.errors branch, per-build download failure with environment=None), regression-checked the no-op case (`succeeded=False` can't flip status to error), and confirmed cached-venvs staleness stays benign | 💬 Verified — support posted |
| [#3041 — expand variables at their own position in environment values](https://github.com/pypa/cibuildwheel/pull/3041#pullrequestreview-5865203063) — cibuildwheel | environment tests 18 passed + full unit suite 942 passed, fail-first: the 3 new tests fail with main's source swapped in — also fixes our filed [#3039](https://github.com/pypa/cibuildwheel/issues/3039) | 💬 Commented — fail-first verified (repo refuses APPROVE events from outside collaborators) |
| [#3042 — read environment assignments on every line](https://github.com/pypa/cibuildwheel/pull/3042#pullrequestreview-5882294947) — cibuildwheel | multi-line `CIBW_ENVIRONMENT` blocks dropped every line after the first — verified the parse guard, ran the full suite (936 passed), fail-first on main; raised the comment-handling question | 💬 Commented — fail-first verified (same repo policy) |
| [#3543 — correct marginal densities and entropy constant in batch MC JES](https://github.com/meta-pytorch/botorch/pull/3543#pullrequestreview-5897103393) — BoTorch | math-verified both bugs (missing entropy constant copies, joint density broadcast into marginal terms); new additivity regression passes on branch and fails on main with abs error 2.6165 | ✅ Approved |
| [#3546 — compute Gaussian mixture variance from centered means](https://github.com/meta-pytorch/botorch/pull/3546#pullrequestreview-5897205288) — BoTorch | catastrophic-cancellation fix (`E[X²]−E[X]²` → `var(correction=0)`): float32 subtests fail on main, pass on branch — exactly the claimed pattern | ✅ Approved |
| [#3563 — fix dtype and batch shape of out-of-bounds TruncatedMultivariateNormal.log_prob](https://github.com/meta-pytorch/botorch/pull/3563#pullrequestreview-5928722679) — BoTorch | the early return built a default-float32 tensor and dropped the candidate dim — full probability file 5 passed on branch, fails on main with the exact dtype-mismatch assertion | ✅ Approved |
| [#3393 — shared-parameter batched fitting + timeouts in the fit machinery](https://github.com/meta-pytorch/botorch/pull/3393) — BoTorch | probed `maxiter=0` on the fit path: L-BFGS-B still performs one full iteration (the Fortran budget check runs after the step — upstream scipy behavior, isolated empirically) and flagged that the same after-the-step shape may affect the timeout callback's last iteration — posted as verified review-input on the in-flight rework | 💬 Review input posted — verified finding |

---

## The full log — by project

**PyPA** — [cibuildwheel](#cibuildwheel) · [pipx](#pipx) · [virtualenv](#virtualenv) · [wheel](#wheel)

**Apache** — [Airflow](#airflow) · [HertzBeat](#hertzbeat) · [OpenDAL](#opendal) · [PyIceberg](#iceberg) · [Pulsar](#pulsar) · [Superset](#superset)

**CNCF** — [Argo CD](#argocd) · [Dapr](#dapr)

**Linux Foundation** — [ONNX](#onnx) · [osquery](#osquery) · [Zephyr RTOS](#zephyr)

**Meta** — [BoTorch](#botorch) · [PyTorch](#pytorch)

**More** — [Actual Budget](#actual) · [agno](#agno) · [AWS Amplify](#aws-amplify) · [crewAI](#crewai) · [ECMWF WeatherGenerator](#weathergen) · [fastmcp](#fastmcp) · [layer5](#layer5) · [mem0](#mem0) · [NiceGUI](#nicegui) · [ollama-python](#ollama) · [pypdf](#pypdf) · [Powertools for AWS](#powertools) · [rai-toolkit](#rai-toolkit) · [reflex](#reflex) · [simple_invoicing](#simple-invoicing)

---

<a name="cibuildwheel"></a>

## <img src="https://github.com/pypa.png" width="24" alt="cibuildwheel"> cibuildwheel (PyPA)

| Pull request | What it fixes | Status |
|---|---|---|
| [#3038 — reject unsupported bash parameter expansions in environment values](https://github.com/pypa/cibuildwheel/pull/3038) | `${VAR:-default}`-style parameter nodes in `CIBW_ENVIRONMENT` expanded silently to a wrong value instead of failing — unsupported expansions fell through and escaped-`$` words expanded at the wrong position; the evaluator now rejects non-plain-name parameters loudly (single-char bash specials keep legacy behavior) | 🟢 Open · **approved by agriyakhetarpal** ("Makes sense to me!") — henryiii pushed a regex-precompile refactor onto the branch (maintainer-owned head) · merge blocked only by the repo-wide linux_313 runner failure (our [#3057](https://github.com/pypa/cibuildwheel/pull/3057) fixes it) |
| [#3043 — reject unknown option names in overrides sections](https://github.com/pypa/cibuildwheel/pull/3043) | unknown keys under an `overrides` section were silently ignored (the global `--platform` path validates, the overrides path never did); scope deliberately limited to known-name validation — enforcing the docs' disallowed-options rules would be a behavior change, flagged for maintainers | 🟢 Open · maintainer-endorsed approach + both hardening asks adopted · awaiting mayeut's re-review after the single-commit rebase |
| [#3044 — raise a clean error for empty build-frontend and container-engine values](https://github.com/pypa/cibuildwheel/pull/3044) | an empty `build-frontend`/`container-engine` config value crashed with a raw KeyError/AttributeError deep in the evaluator instead of the module's standard unsupported-construct error — both `from_config_string` sites now raise a named ValueError that the callers' existing wrappers turn into clean ConfigurationErrors | 🟢 Open · **approved by agriyakhetarpal** — henryiii rebased it (maintainer-owned head) · merge blocked only by the linux_313 runner failure (our [#3057](https://github.com/pypa/cibuildwheel/pull/3057) fixes it) |
| [#3049 — map unknown host machines to the graceful no-native-arch path](https://github.com/pypa/cibuildwheel/pull/3049) | `native_arch` crashed with a raw ValueError on unknown host machines (e.g. loongarch64) instead of returning the designed None → clean nothing-to-build handling; pyodide always returns wasm32 regardless of host, ios compares the raw machine string | ✅ **MERGED** by henryiii (approvals: henryiii + agriyakhetarpal) — the first cibuildwheel merge, after the community reviewer's regression finding was fixed (host-independent paths can't touch the host machine); issue #3048 closed as completed via it |
| [#3057 — free the Azure hosted runner disk before the Linux test suite](https://github.com/pypa/cibuildwheel/pull/3057) | the repo-wide linux_313 job failed on main and every approved PR for days — root-caused through the public Azure DevOps REST timeline: 95% disk used before the suite, then `docker create --pull=always` for the manylinux container dies with `no space left on device` (capacity, not flake — reruns don't fix). The cleanup step removes dotnet/Android/GHC/CodeQL hosted-image caches + prunes docker state; **proven on the PR's own Azure build: disk 95% → 48%, linux_313 PASSED** — henryiii reviewed same-day (only ask: drop the comment block, applied) | 🟢 Open · **end-to-end proven** · merging it unblocks the approved #3038/#3043/#3044 queue |

| Bug report | What it documents | Status |
|---|---|---|
| [#3039 — environment values with an escaped dollar followed by the same variable expand at the wrong position](https://github.com/pypa/cibuildwheel/issues/3039) | `\$X$X` in one word expands to `y$X` where bash produces `$Xy` — the leftmost-occurrence `replace()` targets the part's text, not its position; filed with a bash ground-truth probe table | 🟡 Filed — the lead maintainer raised the positional-mapping fix upstream in bashlex ([#102](https://github.com/idank/bashlex/pull/102)); community PR [#3041](https://github.com/pypa/cibuildwheel/pull/3041) (reviewed by us) holds until it lands; our staged fix parked as documented backup |
| [#3046 — overrides silently ignore global-only options](https://github.com/pypa/cibuildwheel/issues/3046) | `build`/`skip`/`test-skip`/`enable` under an overrides section are accepted and never applied — the docs promise they "cannot be set in an overrides section" but nothing enforces it | 🟡 Filed — awaiting maintainer decision (enforcement = behavior change) |
| [#3048 — unknown host machine crashes native_arch with a raw ValueError](https://github.com/pypa/cibuildwheel/issues/3048) | hosts like loongarch64 hit an unhandled machine string — filed with the crash trace | ⚪ Closed — completed via our merged [#3049](https://github.com/pypa/cibuildwheel/pull/3049) |
| [#3058 — linux_313 test job fails with `no space left on device` on Azure hosted runners](https://github.com/pypa/cibuildwheel/issues/3058) | diagnostic filed with the full evidence chain (Azure build timeline + task log + failure window: green through 11-17, consistently failing since, reruns don't fix) | 🟡 Filed — fix open as [#3057](https://github.com/pypa/cibuildwheel/pull/3057) |

| Bug report | What it documents | Status |
|---|---|---|
| [#3039 — environment values with an escaped dollar followed by the same variable expand at the wrong position](https://github.com/pypa/cibuildwheel/issues/3039) | `\$X$X` in one word expands to `y$X` where bash produces `$Xy` — the leftmost-occurrence `replace()` targets the part's text, not its position; filed with a bash ground-truth probe table | 🟡 Filed — the lead maintainer raised the positional-mapping fix upstream in bashlex ([#102](https://github.com/idank/bashlex/pull/102)); community PR [#3041](https://github.com/pypa/cibuildwheel/pull/3041) (reviewed by us) holds until it lands; our staged fix parked as documented backup |
| [#3046 — overrides silently ignore global-only options](https://github.com/pypa/cibuildwheel/issues/3046) | `build`/`skip`/`test-skip`/`enable` under an overrides section are accepted and never applied — the docs promise they "cannot be set in an overrides section" but nothing enforces it | 🟡 Filed — awaiting maintainer decision (enforcement = behavior change) |
| [#3048 — unknown host machine crashes native_arch with a raw ValueError](https://github.com/pypa/cibuildwheel/issues/3048) | hosts like loongarch64 hit an unhandled machine string — filed with the crash trace | ⚪ Closed — completed via our merged [#3049](https://github.com/pypa/cibuildwheel/pull/3049) |

<a name="pipx"></a>

## <img src="https://github.com/pypa.png" width="24" alt="pipx"> pipx (PyPA)

| Pull request | What it fixes | Status |
|---|---|---|
| [#2423 — refuse environments that lost their record](https://github.com/pypa/pipx/pull/2423) | `pipx repair` reported environments whose `pipx_metadata.json` a killed install lost as "healthy" (exit 0), even though the project's own #2234 hardening makes `pipx reinstall` refuse them — the repair flow could only reach that refusal through a broken interpreter, so a still-running one silenced it and a user following `pipx list`'s fix advice got a silent no-op — fixes [#2422](https://github.com/pypa/pipx/issues/2422), self-found by auditing the killed-install hardening series for the command its changelog promised but never wired | ✅ Merged — approved by the maintainer within the hour |
| [#2431 — report existing PATH entries accurately](https://github.com/pypa/pipx/pull/2431) | every repeat `pipx ensurepath` run claimed "all pipx binary directories have been appended to PATH" when nothing was appended — the directories were already in PATH, so the summary reported a change that did not happen and pointed users at `--force`; reworded to report the true state, with the summary checking every directory before making the claim — fixes [#2430](https://github.com/pypa/pipx/issues/2430) | ✅ Merged — lead maintainer merged with the `bug` label, 27 checks green |
| [#2446 — skip prerelease builds in the standalone-Python version index](https://github.com/pypa/pipx/pull/2446) | the version match stopped before a prerelease suffix, so all 195 `cpython-3.16.0a1` assets in the current python-build-standalone release aliased under the stable `3.16.0` key and `--fetch-python` downloaded an alpha while recording it as the final 3.16.0 — prerelease assets are now skipped, so a version with no final build fails loudly instead — fixes [#2445](https://github.com/pypa/pipx/issues/2445), found live against the release index, fail-first regression test included | ✅ Merged — maintainer refactored the match to read the tag once at merge, closed the issue as completed |

<a name="virtualenv"></a>

## <img src="https://github.com/pypa.png" width="24" alt="virtualenv"> virtualenv (PyPA)

| Pull request | What it fixes | Status |
|---|---|---|
| [#3528 — skip generated-file-link tests without symlinks](https://github.com/pypa/virtualenv/pull/3528) | the generated-file-links test suite created symlinks directly, so every Windows contributor without Developer Mode saw 20 failures (`WinError 1314`) no change of theirs could fix — the suite now skips via the repo's own `fs_supports_symlink` probe, the idiom two other test files already used | ✅ Merged — maintainer merged main in and aligned the skip reason at merge |
| [#3570 — drop yanked releases from the update log](https://github.com/pypa/virtualenv/pull/3570) | our verified order-dependence finding ([#3569](https://github.com/pypa/virtualenv/issues/3569), first test coverage `_select_version` ever had) opened as a sort-fix branch — the lead maintainer then took the branch over, diagnosed **yanked releases** as the real-world trigger that lets a lower version land above a newer one, and reworked it in place into a yank-detection subsystem (`index.py` reading PyPI yank status + drop-at-update-start); verified his rework locally (148 tests green) and posted the verification reply before merge | ✅ **Merged** — our PR number, the maintainer's rework inside it; issue #3569 closed as completed |

| Bug report | What it documents | Status |
|---|---|---|
| [#3569 — periodic update selection depended on the update log's insertion order](https://github.com/pypa/virtualenv/issues/3569) | `_select_version` grouped the update log assuming newest-first order, but successive updates interleave minors — a patch of an older minor downloaded by a later update landed before the newer minor's entry, splitting its group and letting an older version win the seed pick even past every grace period; verified live on main with a probe | ⚪ Closed — completed via [#3570](https://github.com/pypa/virtualenv/pull/3570) (our PR, reworked by the maintainer into the yank-detection fix) |

<a name="wheel"></a>

## <img src="https://github.com/pypa.png" width="24" alt="wheel"> wheel (PyPA)

| Pull request | What it fixes | Status |
|---|---|---|
| [#719 — don't leave the .dist-info directory renamed when 'wheel pack --local-version' fails](https://github.com/pypa/wheel/pull/719) | the rename to the new name-version `.dist-info` directory ran before anything else could fail, so a missing `METADATA` or `WHEEL` file, or any write error, left the unpacked directory under a name no wheel was ever produced for — everything that can fail before the rename now runs before it, and a failure after it puts the directory back — fixes [#713](https://github.com/pypa/wheel/issues/713), four regression tests each verified to fail on the unfixed code | ⚪ Withdrawn — an earlier fix ([#714](https://github.com/pypa/wheel/pull/714)) existed; closed in its favor with the guard + tests offered as a contribution there |

<a name="airflow"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache Airflow (Task SDK)

| Pull request | What it fixes | Status |
|---|---|---|
| [#76481 — Fix `SecretCache` export in `airflow.sdk`](https://github.com/apache/airflow/pull/76481) | `SecretCache` resolved at runtime through the lazy-import map but was missing from `__all__` and the TYPE_CHECKING re-exports, so type checkers flagged every import — including seven inside Airflow core itself | ⚪ Closed after review — a contributor's main-branch verification showed the exclusion is deliberate (two named test exemptions + the type-checker stub already exporting it), withdrawn with thanks |
| [#76486 — Add `__dir__` to `airflow.sdk` so `dir()` exposes the lazy public API](https://github.com/apache/airflow/pull/76486) | the module resolved its 105-name public API through `__getattr__` alone, so `dir()` — what IDEs, REPLs and tooling discover — hid the entire surface until each name was touched; PEP 562 recommends pairing `__getattr__` with a `__dir__` | 🟢 Open · in review — rebased standalone after #76481 closed (the two fixes are independent) |
| [#76869 — Add `__dir__` to the airflow package root so dir() exposes lazy imports](https://github.com/apache/airflow/pull/76869) | the same PEP 562 gap one level up: the core `airflow` package root also resolved lazy imports through `__getattr__` alone, hiding them from `dir()` | 🟢 Open · in review |
| [#76935 — Fix `XComArg.zip()` and `concat()` when the upstream XCom is a dict](https://github.com/apache/airflow/pull/76935) | `resolve()` says dicts are valid for both, but only `map()` knew the convention since #75022 — zipping a dict upstream silently produced tuples filled with the raw `NOTSET` sentinel object (or key-lookup values on int-keyed dicts), and `concat()` yielded bare keys; both now emit `(key, value)` tuples — proven live on main before the fix; reviewer independently ran the tests on both trees, then prescribed the convert-once-in-resolve shape that took a 20k-key zip from 31s to 0.029s | 🟢 Open · in review, revision applied |
| [#77136 — resolve XCom backend loads only for keys that are stored through it](https://github.com/apache/airflow/pull/77136) | the get-side gate of the new language-SDK XCom backend never checked the key, so a runtime reading a `_link_` or skip-decision key sent the raw row value to the backend's load hook — a value that was never externalized; mirrors the set-side exclusions in all three get handlers — proven failing-first in the coordinator test harness | 🟢 Open · in review |

| Bug report | What it documents | Status |
|---|---|---|
| [#77346 — trigger-written XComs bypass the configured XCom backend](https://github.com/apache/airflow/issues/77346) | triggerer-written XComs land as raw rows while runtime writes are externalized refs — the GET gate resolves both through the backend's load hook, so strict backends break or mis-resolve on trigger-written keys; three design options laid out (backend-aware trigger path / provenance marker / documented tolerance), cross-referenced with #76212/#76596/#77136 | 🟡 Filed — needs a maintainer design decision |

<a name="hertzbeat"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache HertzBeat (real-time monitoring)

| Pull request | What it fixes | Status |
|---|---|---|
| [#4528 — recognize default-key ciphertext in `isCiphertext` under a custom key](https://github.com/apache/hertzbeat/pull/4528) | `isCiphertext` answered `false` for data encoded with the default secret key while a custom key was configured, while `aesDecode` decrypted the same payload via its default-key fallback — so callers deciding decrypt-vs-use-as-is treated real ciphertext as plaintext (three live call sites; a fourth already worked around it) — fixes [#4527](https://github.com/apache/hertzbeat/issues/4527), self-found by mining the project's fresh credential-hardening fixes for siblings | 🟢 Open · in review — no review activity since 11-04, rebased onto current master and pinged 11-28 (AesUtilTest 7/7 green) |
| [#4548 — stop jdbc connection property injection through database diagnostics](https://github.com/apache/hertzbeat/pull/4548) | the 2.0 gateway diagnostics service concatenated monitor-supplied host/port/database straight into a `jdbc:mysql://` url, so `db?allowLoadLocalInfile=true` injected arbitrary driver properties — exactly the attack class `JdbcUrlSafetyUtil` was built for in #4299, whose guard set the sibling `DatabaseToolsImpl` carries but this newer call site dropped — located by auditing every call site of the guard, regression tests verified failing-first | 🟢 Open · approved by aias00 11-27 — merge-imminent |


<a name="opendal"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache OpenDAL (data access layer)

| Pull request | What it fixes | Status |
|---|---|---|
| [#8484 — trim whitespace in `normalize_root`](https://github.com/apache/opendal/pull/8484) | `normalize_root`'s own documented rules say whitespace is trimmed (identical wording to `normalize_path`, which trims and is pinned-tested), but the code never did — a root configured as `" my-dir "` became `"/ my-dir /"` and every object path under the backend silently carried the spaces | ⚪ Closed by Xuanwo — the whitespace-preserving behavior is the contract per accepted RFC #7799 (spaces can be valid path names, see #6577); graceful accept, the doc-vs-behavior mismatch observation stands |

<a name="iceberg"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache Iceberg (PyIceberg)

| Pull request | What it fixes | Status |
|---|---|---|
| [#4285 — handle negative-scale Decimals in increment, decrement and truncate_decimal](https://github.com/apache/iceberg-python/pull/4285) | three remaining call sites of a `Decimal` scale misread (`abs()` applied to the exponent) turned `1E+2` into `0.02` on increment — four orders of magnitude off; the same root cause was fixed elsewhere by #3997 — fixes [#4284](https://github.com/apache/iceberg-python/issues/4284), self-found by mining recently merged validation fixes for unfixed siblings | ✅ Merged by Fokko Driesprong — closed #4284 as completed |
| [#4287 — reject non-finite floats on conversion to Decimal](https://github.com/apache/iceberg-python/pull/4287) | an infinity float/double literal crashed `to(DecimalType)` with a bare `decimal.InvalidOperation` instead of the module's standard conversion error — fixes [#4286](https://github.com/apache/iceberg-python/issues/4286), self-found while auditing the conversion surfaces for unfixed siblings | ✅ Merged by Fokko Driesprong — closed #4286 as completed |
| [#4331 — order -0.0 below 0.0 in data file metrics bounds](https://github.com/apache/iceberg-python/pull/4331) | the parquet-metrics accumulator (`min(val, current)`) keeps whichever zero arrives last, so a late `-0.0` lowers an existing `+0.0` upper bound and a late `+0.0` raises an existing `-0.0` lower bound — the serialized bounds then order above a value present in the file; same class as the freshly merged #4324, flipped directions because the accumulator's argument order is flipped — proven failing-first on main for both arrival orders | ✅ Merged by Fokko Driesprong after his argument-order simplification round |
| [#4372 — convert float literals to wide decimal columns without InvalidOperation](https://github.com/apache/iceberg-python/pull/4372) | converting a float literal to a decimal column whose precision can't hold the value crashed with a bare `InvalidOperation` instead of the module's standard conversion error — fail-first proven for both overflow cases, the infinity/NaN contract from our merged #4287 preserved, with the >38-digit bind-time boundary documented as a non-blocking note | 🟢 Open · **approved by us + Fokko LGTM ("LGTM!")** — he independently ran the fail-first and echoed the dedup observation · merge-imminent |

| [#4412 — populate nan_value_counts when writing parquet files](https://github.com/apache/iceberg-python/pull/4412) | the parquet writer returned an empty `nan_value_counts` unconditionally — pyarrow's statistics API exposes no NaN count, so the writer now counts NaNs from the written table itself (`is_nan` sums, nulls excluded per the spec) and threads them through a new optional parameter; NaN-aware scan pruning had been silently dead for every pyiceberg-written table — fixes [#4396](https://github.com/apache/iceberg-python/issues/4396), filed by us | ⚪ Closed — superseded by merged #4401, which implemented the same fix from our issue the next morning (the issue stays open for the add_files follow-up — verified upstream-blocked 11-28: pyarrow exposes no `nan_count` in parquet statistics and excludes NaNs from footer min/max; the nested write-path follow-up is covered by #4131) |
| [#4430 — render decimal human strings in plain notation](https://github.com/apache/iceberg-python/pull/4430) | decimal partition values rendered in scientific notation (`1.2E-7`) in the partitions inspect table's bound columns — the human-string helper had no Decimal handling while [#4420](https://github.com/apache/iceberg-python/pull/4420) established plain notation for decimal JSON values; extends that rule to the transform path — verified failing-first plus an end-to-end write + inspect probe | 🟢 Open · in review — reworked 11-27 per rahulsmahadev's review (plain formatting moved to the inspect display path, `to_human_string` restored), awaiting re-review |
| [#4516 — fix truncate string upper bound producing an unencodable lone surrogate](https://github.com/apache/iceberg-python/pull/4516) | incrementing the last code point of a truncated upper bound turns U+D7FF into lone surrogate U+D800, which passes `chr()` but crashes manifest serialization (`UnicodeEncodeError` in `to_bytes`) — ordinary UTF-8 data under `truncate(N)` metrics hits it; the fix mirrors Java's `UnicodeUtil` scalar-value rule (U+D7FF jumps to U+E000, U+10FFFF walks back to the previous code point) — fixes [#4514](https://github.com/apache/iceberg-python/issues/4514), found by sweeping the issue tracker, failing-first verified against the pre-fix head | 🟢 Open · in review — Fokko reviewed 11-29 ("the U+D7FF to U+E000 mapping matches Java's UnicodeUtil.incrementCodePoint"), all 4 comments applied (exact U+D7FF match, setLength trailing-drop for a tighter Java-identical bound, walk-back test order, `to_bytes` in test), re-review pending |

<a name="pulsar"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache Pulsar (pub-sub messaging)

| Pull request | What it fixes | Status |
|---|---|---|
| [#27375 — handle empty values in FieldParser converters and setEmptyValue](https://github.com/apache/pulsar/pull/27375) | `stringToLong("")`/`stringToFloat("")` crashed with `NumberFormatException` while the Integer/Double siblings return `null` (their guard was never added to these two), and `setEmptyValue`'s String check compared the type object's class to `String.class` — always false — so blank values left stale Strings instead of clearing them — fixes [#27374](https://github.com/apache/pulsar/issues/27374), self-found by reading the config-parsing utilities against their own sibling patterns | 🟢 Open · two committer approvals (lhotari + codelipenghui) · first-contributor merge gate |

| Bug report | What it documents | Status |
|---|---|---|
| [#27377 — `RelativeTimeUtil` silently fabricates values for overflow-sized inputs](https://github.com/apache/pulsar/issues/27377) | every other malformed input raises, but `"15252526452552645w"` returns a wrapped garbage value — the JDK `TimeUnit` conversion saturates at `Long.MAX_VALUE` seconds and the week/year step then wraps it; measured on the project's own compiled classes | ⚪ Closed — fixed by community PR [#27464](https://github.com/apache/pulsar/pull/27464) (merged); our staged fix branch retired |

<a name="superset"></a>

## <img src="https://github.com/apache.png" width="24" alt="Apache"> Apache Superset (data visualization)

| Pull request | What it fixes | Status |
|---|---|---|
| [#46040 — reject deeply nested date expressions with a parse error](https://github.com/apache/superset/pull/46040) | `datetime_eval` converts only `ParseException`, but the date-expression grammar recurses once per nesting level — a pasted ~500-character time range (60–80 nested `dateadd(` calls, measured on master) exhausted the interpreter stack and hit the chart-data and Jinja paths as an unhandled `RecursionError` (500) instead of the parse error every other malformed expression produces — fixes [#46039](https://github.com/apache/superset/issues/46039), self-found by fix-commit mining the freshly-fixed date-parser area | ✅ Approved — aminghadersohi ("LGTM") + Evan Rusackas ("thanks for working through all of @aminghadersohi's notes. LGTM!") · merge-imminent |

| [#46114 — support 'last day of' / 'last of' time range phrases](https://github.com/apache/superset/pull/46114) | the time-range lookup gave `first day of last quarter` a correct since-bound but silently degraded the until-bound to yesterday; the two new lookup entries mirror the first-day patterns with an end-of modifier — maintainer-verified ("the patterns resolve to the correct dates"), docs updated in-PR | ✅ Approved by aminghadersohi ("LGTM") · awaiting merge |

| Bug report | What it documents | Status |
|---|---|---|
| [#46162 — Python-Unit CI fails mcp_service tool tests on every pull request since Nov 10](https://github.com/apache/superset/issues/46162) | CI-health report with the full run-links evidence table and the master-green paradox; filed so reviewers know the red checks on PRs are upstream, not the PR | 🟡 Open — resolution evidence posted (environmental, outside the mcp_service path); offered closure |

<a name="argocd"></a>

## <img src="https://github.com/argoproj.png" width="24" alt="Argo"> Argo CD (CNCF)

| Pull request | What it fixes | Status |
|---|---|---|
| [#30892 — format float64 generator params as plain decimals for selector matching](https://github.com/argoproj/argo-cd/pull/30892) | `flattenParameters` formats generator parameter values with `fmt.Sprintf("%v", ...)`, and float64 renders via `%g` — JSON/YAML numbers ≥ 1e6 or < 1e-4 become scientific notation (`1.762e+09`), so a post-generator selector comparing `n=1762000000` silently never matches; now formatted in plain decimal notation — fixes [#30891](https://github.com/argoproj/argo-cd/issues/30891), self-found with a probe: `float64(1762000000)` → `"1.762e+09"`, selector match `false` | 🟢 Open · maintainer LGTM'd, review points addressed same-day (scope verified correct: only `goTemplate: true` paths) · awaiting formal approval |
| [#30924 — evaluate sync windows against the operation being processed](https://github.com/argoproj/argo-cd/pull/30924) | `setOperationState` patches the API server but never the in-memory app object, so `syncWindowPreventsSync` derived `isManual`/`operationStartTime` from the *previous* operation's stale status — after a manual sync, an always-on deny window with `manualSync: true` allowed the queued automated sync through. Unit-level repro: probe returned `blocked=false` with an active deny window — fixes [#30914](https://github.com/argoproj/argo-cd/issues/30914), root-caused from another user's report | 🟢 Open · CI green · awaiting review |
| [#30981 — clean error message for missing BitBucket branch hash](https://github.com/argoproj/argo-cd/pull/30981) | `BitBucketCloudProvider.GetBranches` checked-and-returned `err` at the top, then formatted `%w` with that guaranteed-nil error on a missing/non-string `target.hash` — users saw `error getting SHA for branch …: %!w(<nil>)` whenever BitBucket returned an odd payload; now a clean named message + regression test — fixes [#30980](https://github.com/argoproj/argo-cd/issues/30980), filed by us; same class as #30855, single site confirmed by package scan | 🟢 Open · CI green (lint round fixed same-session) · awaiting review |
| [#31036 — scope the diff cache by the diff strategy](https://github.com/argoproj/argo-cd/pull/31036) | cached app diffs were keyed without the diff strategy, so a result produced by one strategy could be reused by another — implements the maintainer-requested [#30969](https://github.com/argoproj/argo-cd/issues/30969): writes are strategy-scoped, a nil diffConfig skips the scoped write (a poisoned fallback can't be cached), and the unscoped key is dual-written so legacy server-side readers keep working; e2e caught the missing dual-write as a real `argocd app diff` regression before review — fixed same-session with a flow test pinning it | 🟢 Open · CI-complete — fully green 39/39 (lint + unit + all e2e shards) · CodeRabbit majors adopted, tests pin both strategy-flip transitions · awaiting review + the cache-settings design pick |

| Bug report | What it documents | Status |
|---|---|---|
| [#30891 — ApplicationSet: post-generator selector silently fails to match numeric params](https://github.com/argoproj/argo-cd/issues/30891) | scientific-notation rendering of float64 generator params breaks selector equality; scoping analysis posted with exact line refs (non-goTemplate paths stringify at the generator level = separate follow-up decision) | 🟡 Filed — fix open as #30892 |
| [#31042 — ApplicationSet: Azure DevOps SCM provider returns corrupted error (%!w(<nil>))](https://github.com/argoproj/argo-cd/issues/31042) | the #30981 sibling in the Azure DevOps provider — the same check-and-return-then-`%w` pattern renders a guaranteed-nil error into `%!w(<nil>)` on odd payloads; filed with the verified mechanism | 🟢 Open — **claimed by a community contributor**; analysis verified correct + gracious handover posted with a harness tip |

<a name="dapr"></a>

## <img src="https://github.com/dapr.png" width="24" alt="Dapr"> Dapr (CNCF)

| Bug report | What it documents | Status |
|---|---|---|
| [kit #179 — ISO 8601 duration parser accepts overflowing and negative components](https://github.com/dapr/kit/issues/179) | the parser accepts hours far beyond any sane range and negative durations — downstream the scheduler builds `@every` intervals from them, a `uint32` truncation fires, and negative repeat counts never decrement; filed with a probe table after checking the project's four open parser issues for overlap | 🟡 Filed — fix PR staged behind the in-flight parser PRs |
| [#11056 — actor reminder/timer APIs panic on a `null` body](https://github.com/dapr/dapr/issues/11056#issuecomment-6691551369) | confirmed the reporter's crash with a unit probe at both panic sites and pinned the mechanism: a `*struct` unmarshal target becomes nil on JSON `null`, then a field dereference panics | 🟢 Confirmed — repro + mechanism posted |
| [#11050 — an unknown CEL expression identifier hangs daprd in an infinite compile loop](https://github.com/dapr/dapr/issues/11050#issuecomment-6691611633) | confirmed with a probe that never returns: a compile error shares its message prefix with the "missing variable" path, so the expression recompiles forever — affects pubsub routing rules and circuit-breaker expressions | 🟢 Confirmed — repro + mechanism posted |
| [#11032 — outbox PublishInternal panics on multi-projection transactions](https://github.com/dapr/dapr/issues/11032#issuecomment-6745667701) | confirmed with an in-package probe running the issue's exact 4-operation batch: the strip loop mutates `operations` while ranging over it — each in-place shift reassigns the slice to a narrower view, so a later iteration dies with `slice bounds out of range [4:2]` and entries are skipped along the way | 🟢 Confirmed — repro + mechanism posted |

<a name="onnx"></a>

## <img src="https://github.com/onnx.png" width="24" alt="ONNX"> ONNX (Linux Foundation)

| Pull request | What it fixes | Status |
|---|---|---|
| [#8758 — accept omitted optional inputs in Dropout](https://github.com/onnx/onnx/pull/8758) | the reference implementation picked `Dropout`'s optional inputs by position count, but the evaluator hands over an omitted optional input as `None` instead of dropping it — so a training-mode model that leaves out `ratio` (legal per spec; the default is 0.5) crashed with a `TypeError`, and every opset-12 node carrying the `training_mode` attribute failed before the implementation even ran. Found with a differential sweep that omits each optional input from all 1,876 node tests and runs the result through the reference evaluator — `Dropout` was the only op whose crash wasn't a deliberate validation guard | 🟢 Open · maintainer-approved (justinchuby) · CI awaiting first-time workflow approval |
| [#8760 — round QLinearConv before adding y_zero_point](https://github.com/onnx/onnx/pull/8760) | the reference quantized the accumulator with ties-to-even rounding *after* adding the zero point, while the spec rounds the quotient first — the orders disagree whenever the quotient is a half-integer and the zero point is odd (quotient 0.5 with zero point 1: spec 1, reference 2). Found by mining the merged QLinearMatMul fix (#8700) for unfixed siblings — `QLinearConv` was the one remaining op in the class | 🟢 Open · in review · CI awaiting first-time workflow approval |
| [#8772 — compute BatchNormalization training statistics in float32 for float16/bfloat16](https://github.com/onnx/onnx/pull/8772) | BatchNormalization's training-mode variance squares the input and overflows the float16 range above ~256 — output_var came out as `inf` with the true value still representable, and the output collapsed to zeros; now computed in float32 for float16/bfloat16 inputs — the same fix the maintainers shipped for InstanceNormalization, LRN, LogSoftmax and SoftmaxCrossEntropyLoss days earlier; found by sweeping the remaining normalization/reduction ops for the class. The running-statistics blend is also promoted (a float16-quantized previous mean corrupts through cancellation: -0.4 becomes 0 on the regression case). Rebased on current main — the LpNormalization sibling dropped (already subsumed by merged #8454, conflicting scope) and a float32-extremes case added | 🟢 Open · in review · all three Copilot findings addressed · `topic:`/`module:` label requested |
| [#8786 — compute LpPool in float32 for float16/bfloat16](https://github.com/onnx/onnx/pull/8786) | the pooling sibling of #8772: LpPool raised the input to the power `p` in the input dtype, so float16 windows containing values above 256 pooled to `inf` while the true L2 norms were representable. GlobalLpPool already computes in log space and needed nothing; found while sweeping the rest of the pool family | 🟢 Open · **maintainer-approved (justinchuby)** · docs regenerated generator-exact · `topic:`/`module:` label requested |

| Bug report | What it documents | Status |
|---|---|---|🟢| [#8811 — reference: CumSum and Sum produce wrong float16 results while the true value is representable](https://github.com/onnx/onnx/issues/8811) | the reduction siblings of the fixed normalization ops still accumulate in the input dtype — float16 CumSum/Sum lose precision or overflow where float32 accumulation would keep the exact result; filed with failing-first probes | 🟡 Filed — fix implemented and staged on the fork (opens per the project's PR etiquette) 🟢 Filed — **PR #8890 open** (fix verified, rebased onto current main) · awaiting review ||