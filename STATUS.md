# Clusterlink acceptance status

## Vacated jobs keep their state (branch `evict-resume`, unreleased)

Before this change a job vacated on the remote pool restarted from its inputs,
even when it saved its state on SIGTERM and asked for `ON_EXIT_OR_EVICT`. BLAHP
writes `when_to_transfer_output = on_exit` into every remote submit file, and the
wrappers ran their child in the foreground, so HTCondor's TERM ended `launch.sh`
and the container's PID namespace then killed the payload with SIGKILL. The hook
now appends the job's `ON_EXIT_OR_EVICT` after BLAHP's line, and both `launch.sh`
and the in-container `run.sh` start their child in the background, forward TERM,
and wait for its real exit status.

Validation: 84 unit tests pass. The new launcher tests (TERM reaches a payload that
saves before exiting, with its stdin and default INT/QUIT handling, and a TERM
during container setup does not trigger the extraction fallback) and the hook test
fail against `f2755e2`. With the real private Apptainer 1.5.4 and a SIF built on
the workstation, a vacated payload saved within 0.03 s of TERM, left no processes,
and restored its state on the next start. On SU's HTCondor 9.7 pool, a job submitted
with `ON_EXIT_OR_EVICT` through a fresh project was vacated with `condor_vacate_job`
after 12 steps. The remote job recorded `SpooledOutputFiles`, restarted
(`NumJobStarts = 2`) and continued from step 12 to completion; the returned output
carried both runs' log. Jobs without explicit `transfer_output_files` are untested.
Hard kills and node failures are out of scope: nothing is saved or spooled.

## Automated CI integration

The repository now runs installed-wheel regression tests and real HTCondor
integration on pushes, pull requests, manual dispatch, and a weekly schedule.
Ubuntu runners cover Python 3.11 with HTCondor 25.0 and Python 3.12 with 25.x.
All three jobs passed in [run 39496107476](https://github.com/ahnitz/clusterlink/actions/runs/39496107476).
The 81 regressions run outside the checkout; skipped native checks fail the job.
Coverage XML and bounded native logs are retained as artifacts.

The native harness exercises private queue isolation, mixed-site admission,
input/output contents, nonzero exits, restart persistence, removal, local helper
limits, and a real two-node DAGMan chain. Feature-channel tests reserve capacity
for the DAG manager as well as its children. All local probe managers were stopped.

The separate SSH/SIF job provisions two isolated destination accounts and pools,
enrolls through the CLI, activates a real Conda environment, and builds a real SIF.
The successful run verified targeted jobs on both destinations, automatic routing,
input/output checksums, inaccessible submit-side files, per-site requirements and
environments, the image's Python prefix, and nonzero payload exit propagation.
A separate long-running job was cancelled before its natural completion; terminal
remote accounting records are allowed, but active jobs must drain. Cache usage
stayed within budgets, each destination retained one image artifact, and all cache
leases drained. Failure artifacts include queue and scheduler diagnostics; no
cluster credentials or scientific data were required.

These are bounded infrastructure tests, not full PyCBC/Pegasus planning, Slurm
acceptance, or a 20–30k-job capacity claim. See [ci/README.md](ci/README.md) for
commands, fixture provisioning, artifact policy, and remaining coverage gaps.

## Mixed Pegasus sites and local helper admission (0.1.8)

One eligibility predicate now governs routing, private-startd admission, and
CondorIO submit validation. Eligible ordinary vanilla jobs still route by default;
named Pegasus jobs route only for `pegasus_site = "clusterlink"`. Explicit
ineligibility opts out. Shared/symlink jobs retain their local scratch settings
and can run on explicitly allocated private local slots. With no local slots,
unrouted vanilla submissions are rejected with an actionable message, rather
than silently idling. The default remains no private vanilla workers; automatic
system-pool integration and cross-project resource accounting are not implemented.

`pool configure --local-helpers N` persists a separate per-schedd local-universe
job-count cap (default min(8, host logical CPUs)). Local slot and helper counts
appear in status. Invalid negative slots or nonpositive helper limits fail before
settings are written. Scheduler-universe policy is unchanged.

Validation: 81 tests pass, including native ClassAd evaluation of generated rules
for all supported site/eligibility/universe combinations, explicit local slots,
and helper admission at the cap. The 0.1.8 wheel builds. An isolated one-slot
native pool completed shared and symlink vanilla jobs plus a local-universe
helper with exit zero; a clusterlink-site job remained idle rather than executing
on that slot. No remote jobs were submitted and the test manager was stopped.
[Probe evidence](integration/probes/mixed-sites-018.json). This is not a full
mixed scientific workflow or a multi-project capacity test. The
[PyCBC handoff](integration/pycbc/mixed-sites.md) describes the fresh workflow test
and the required explicit local execution budget.

## Native remote attributes by site (0.1.7)

Job attributes named `REMOTE_<ClassAdAttribute>_<enrolled-site>` now select a
native remote attribute for that route. The selected suffix is stripped and the
site value replaces an unsuffixed remote value. Other enrolled-site variants are
removed from the routed copy; the source job is unchanged. Longest enrolled
suffixes win, case-insensitively. The private generated routes protect their
cache-transfer settings from an unprocessed REMOTE_BatchExtraSubmitArgs override.

The batch Condor adapter does not forward arbitrary native attributes itself,
so selected attributes are also emitted into its real submit file. Remote
Requirements replace base job requirements and combine with enrolled-site policy;
remote Rank takes precedence over site/job defaults. Environment uses native
whole-environment replacement, reaches the container, and supports expressions
that evaluate to strings at preparation. Numeric remote resource requests update
both native requests and launcher CPU defaults; working disk receives the usual
image/input overhead. Transport/wrapper fields remain managed and reject remote
overrides. Slurm uses the same suffix selection with its native backend's limited
attribute mappings; no Slurm execution claim is made.

Prepared launcher paths now include destination identity, preventing another
route's settings from overwriting a job's launcher. Raw extra-submit text accepts
literal backslash-n line separators, since native submit custom strings preserve
that spelling. Site-specific raw text replaces global text; it is not appended.

Validation: 79 tests pass and the 0.1.7 wheel builds. Coverage includes paired
route preparations, unchanged source ads, typed expressions, legacy/new
native environment replacement, CPU/disk overrides, generic remote attributes,
raw directives, hook serialization, and real condor_submit parsing. See the
[PyCBC/agent handoff](integration/pycbc/remote-settings.md) for upgrade and usage.

A native dev1 probe (source 41.0, grid 42.0, remote 103649.0) completed with
exit zero. Its source retained a one-CPU request and unchanged local requirements;
the remote job had the selected two-CPU request, requirement, rank, custom marker,
and raw submit directive. The payload verified site-selected environment values,
literal quoting, an empty value, and two-thread defaults. The global remote
requirement was deliberately False and was correctly replaced only for dev1.
Cache leases drained to zero, usage stayed below budget, and the empty test
manager was stopped. Two preliminary probe submissions exposed literal newline
handling in custom attributes; they were removed and the corrected retry passed.
[Evidence](integration/probes/remote-settings-017.json). Other-route isolation is
covered by paired hook tests; this is not a full PyCBC campaign or Slurm test.

## Pegasus workers, job environments, and site policies (0.1.6)

Activation now discovers a full submit-host Pegasus worker archive when the
selected environment lacks worker executables. It adds a separate image prefix,
checks native kickstart and Python worker CLIs inside the image, and includes
archive identity/content in the image cache key. The user's Conda environment is
unchanged. Missing archives from a discovered host installation fail activation
with an explanation. Minimal images also receive a PATH-lookup helper used by
Pegasus; existing environment/system tools take precedence over that helper.

The previous acceptance configuration disabled strict worker-package checking.
The new regression keeps strict checking enabled, stages the mismatched RHEL9
archive into Fedora43, and forces any download attempt to fail. Pegasus rejects
the staged distro tag, then successfully selects the validated bundled 5.1.3
installation through its existing environment-discovery path. No Pegasus scripts
are patched or compatibility checks globally disabled. The integration example
now explicitly enables strict checking; a new full scientific workflow has not
been rerun for this release.

Hooks preserve explicit job Environment/legacy Env values through the container
boundary, including native REMOTE_* precedence. Values are quoted as data and
Apptainer runs with --no-eval. Exported Bash functions are excluded. Unset OpenMP,
MKL, OpenBLAS, NumExpr and Accelerate limits default to RequestCpus; explicit
values and Apptainer overrides win. These settings do not enforce an OS quota.
Native HTCondor already carries environment attributes; this fixes the additional
container boundary and protects explicit values from downstream quoting loss.

`site policy` accepts native remote Condor Requirements and Rank expressions,
visible in status. Requirements combine with the source job requirement; the
site rank replaces source rank for that site. Advanced native submission extras
retain their override behavior. Policies affect future routing and select workers
within a site; they do not schedule across sites or cancel running stragglers.
Slurm rejects these Condor-specific options.

Validation: 74 tests pass and the 0.1.6 wheel builds. Tests include Condor's actual
submit-file environment encoder, quotes/empty values/literal shell syntax,
1- and 4-CPU defaults, explicit override precedence, archive integrity and safe
extraction, and site-policy parsing/preservation. A real local SIF probe passes
Pegasus strict discovery with downloads forbidden and verifies payload values.

A routed dev1 CondorIO probe (source 35.0, grid 36.0, remote 103646.0)
returned exit zero and validated output, including a literal dollar expression,
quotes, an empty value, default one-thread limits and an explicit MKL override.
The remote ad contained the combined site requirement and rank. Cache leases
returned to zero and cache usage remained below its 2 GB test budget; the empty
test manager was stopped. An initial failed remote attempt exposed a runtime
reuse symlink in the test archive; packaging now archives the resolved runtime
contents. [Probe evidence](integration/probes/worker-environment-016.json).
No running user workflow or its installed package was modified.

Relevant native contracts: [Pegasus worker discovery](https://pegasus.isi.edu/documentation/user-guide/data-transfers.html#staging-of-worker-package)
and [HTCondor job environment syntax](https://htcondor.readthedocs.io/en/25.0/man-pages/condor_submit.html).

## Preparation batching and native process tracking (0.1.5)

Concurrent preparation hooks for the same site/image now coalesce cache checks
and lease pins. A leader processes up to 256 waiting leases in one remote check;
followers consume local acknowledgments. There is no batching sleep or new
service. Failed checks publish no acknowledgments; upload/reuse paths pin the
whole group before acknowledgment. Existing per-job leases and deferred releases
remain in use. Isolated single-job checks still require an SSH call.

A dev1 warm-cache sample of 20 jobs took 10.45 s for the previous sequential
checks and 0.52 s for a queued batch. This measures the cache phase, excluding
Python startup and native scheduler work, not end-to-end throughput. Test leases
were released and the cache returned to zero active leases.

New enrollments retain unlimited total jobs but default to 20 idle jobs per
route. Existing explicit limits remain unchanged. The idle buffer includes
pending routing work and limits jobs assigned ahead of actual execution; it
does not cap running jobs at 20. Large aggregate idle limits remain unsafe
without further descriptor/concurrency validation. No unverified
`JOB_ROUTER_MAX_JOBS_PER_CYCLE` setting is emitted.

Private pools now use native user-owned ProcD at a project-local address. A fresh
master start is needed to apply this reliably to an existing installation;
reconfigure alone is not treated as validation. The reported master assertion's
exact cause has not been reproduced. A vanished-PID diagnostic alone is not
proof of that assertion. Process scanning is not disabled or slowed to an hour.

Validation: all 66 tests pass and the 0.1.5 wheel builds. The isolated 950-job
burst assigned 20 jobs to each of four routes, leaving 870 local. Over the
20-second sample, ten sleeping hooks were simultaneously observed and the
router's highest FD was 43. No remote jobs were submitted by that test; its jobs
were removed and all daemons, including ProcD, stopped cleanly. This validates
the bounded configuration, not the reported unrestricted failure or an arbitrary
number of sites. [Evidence](integration/probes/preparation-015.json).

## Worker startup optimization (0.1.4)

Workers first let the bundled Apptainer runtime mount the SIF. A failed setup
retries with `--unsquash` only if the container-side wrapper has not started;
application failures are never replayed by this fallback. Disk reservations
still cover full extraction. New bundles use an uncompressed tar wrapper around
the already-compressed SIF and private runtime. Activation converts a verified
old gzip wrapper without rebuilding its unchanged SIF. Existing compressed
bundles remain readable. Remote cache object names retain their historical
`.tar.gz` suffix for protocol compatibility; extraction detects actual content.

`CLUSTERLINK_TIMING` records in job stderr mark bundle unpacking, container setup,
and payload execution. Native Condor event logs retain transfer timing. This
adds no user configuration or administrator requirements.

The isolated dev1 benchmark measured 0.99–1.01 s for direct mounting plus
NumPy/PyCBC imports versus 14.4–15.1 s with extraction. Outer archive unpacking
fell from 13.8 s to 5.2 s, with about 14% more delivery bytes. These small samples
ran under live host load with uncontrolled filesystem caching, not a cold-cache
or full-workflow benchmark. See [startup evidence](integration/probes/startup-014.json)
and the [reproducible probe](integration/probes/startup_benchmark.py).

Validation: all 62 tests pass and the 0.1.4 wheel builds. A native dev1 CondorIO
job completed with verified NumPy/PyCBC output, a 0.15 s container-start phase,
and no extraction fallback. A real-runtime test with an injected pre-payload
setup failure used extraction and ran its deliberately failing payload exactly
once, preserving exit 7. The dev3/dev4 probes were canceled while still queued
behind busy workers, so they are not successful execution evidence. All three
test caches drained to zero leases and remained within their budgets.

## Concurrent hook snapshot fix (0.1.3)

The exclusive nonblocking packaging lock introduced in 0.1.2 caused concurrent
read-only translation hooks to fail. Hooks also scanned the Conda environment
and repeatedly hashed the image. Activation now publishes `prepared-image.json`
atomically with the verified artifact path, digest, disk requirement, environment
selection, and file identity. Hooks read that snapshot without a packaging lock,
environment scan, or artifact hash. Changed/missing artifact metadata requires
reactivation; source environment changes take effect on the next activation.
The previous snapshot remains readable while activation prepares a replacement.
HTCondor's native failure throttling remains unchanged.

All 60 tests pass, including 64 concurrent preparations across four simulated
routes while an exclusive build lock is held, with hashing and fingerprinting
forbidden. Missing/modified artifacts and selection mismatches are rejected.
The 0.1.3 wheel builds. These are local regression tests, not a new full workflow
or thousands-job throughput benchmark. Existing projects must activate once
after upgrading to publish their snapshot; no fresh workflow plan is needed
solely for this fix.

## Queue limits (0.1.2)

New enrollments default to unlimited total and idle routed jobs, replacing 10/2.
Enrollment accepts explicit limits; `site limits` also accepts `unlimited`.
Existing limits are preserved, including enrollment updates. The native route
uses MaxIdleJobs=-1 and MaxJobs=2147483647 (its integer ceiling, because native
per-route MaxJobs does not support a negative unlimited sentinel). Remote
scheduler policies still apply. Large-scale throughput remains unbenchmarked.

All 57 regression tests pass and the 0.1.2 wheel builds. Tests cover prepared
artifact integrity without provisioning, installer failure logs, hook reuse-only
behavior, explicit enrollment limits, and unlimited/5000-job route generation.
Native idle-limit behavior is described in the [HTCondor Job Router manual](https://htcondor.readthedocs.io/en/main/grid-computing/job-router.html).

## Image preparation outside hooks (0.1.2)

Activation prepares the SIF and its private Apptainer runtime before starting
the manager. Job translation now requires that prepared image: missing, stale,
or damaged artifacts produce a short reactivation instruction instead of an
installer/build inside the hook. Busy image preparation is reported without
waiting on the packaging lock. Installer stdout/stderr go to a project log,
with its path reported on failure. The reported transform timeout has not been
independently reproduced; this removes the expensive build path that could
cause it. First remote cache upload still occurs during job preparation.

## Project setup fixes (0.1.1)

Removed the private manager’s artificial 1 GB memory and default one-CPU
advertisements. HTCondor detects host resources for local-universe helpers;
explicit local-worker slot choices survive configuration regeneration. A live
2 GB helper reproduced the old idle condition and completed after the fix.
Generated protocol helpers start Python directly and remove exported shell
functions, including malformed module initialization inherited from the shell.
A native submit requirement rejects routed shared-filesystem scratch paths
before remote staging; ordinary CondorIO and local-universe jobs remain allowed.

The reported integration project contained submit files referencing another
planning run’s scratch directory. Its retry must use a fresh CondorIO workflow
plan, including child workflows. No changes were made to that agent’s project.

[Setup regression evidence](integration/project-setup-regression.json) records
the local helper, early rejection, and successful dev1 SIF/CondorIO probe
(exit zero, validated output, zero cache leases). All 53 tests pass and the
0.1.1 wheel builds. The other agent’s full workflow retry remains outstanding.

## Completed fresh SIF acceptance

The fresh project `local/pycbc-acceptance` completed its full PyCBC mini search
across SU and OSG on 2026-10-16. It was initialized/enrolled through the normal
CLI, built its own environment image, and submitted once. All 15 DAGs succeeded
with **zero manual interventions**, no rescue restarts, and seven native DAGMan
retry events. The runtime and environment remained unchanged during execution.
The empty private manager was stopped after collecting evidence.

[Full acceptance evidence](integration/pycbc/sif-acceptance.json) records source,
image, environment, configuration and implementation identities, native attempt
outcomes, retry events, and validation results:

- 434 templates, 68 injections, six finite nonempty trigger datasets.
- 166 HTML files, 334 PNG assets, 4,483 local references checked. The upstream
  unconfigured Pegasus dashboard placeholder is reported separately.
- 565 grid attempts completed with exit zero (377 SU, 188 OSG). Other grid
  records include seven removals and one exit 255; grid removals/rerouting and
  DAGMan retry counts describe different events and should not be combined.
- One environment artifact throughout; no hook-output truncations.
- Both caches contain one 751,755,770-byte bundle and have zero active leases.

Retries recovered worker container incompatibility and scheduler/storage
failures. This establishes an unattended end-to-end result, not failure-free
infrastructure or equivalence to a reference scientific analysis.

## Single SIF model and workstation pools

SIF is now the only supported execution model. The project-selected Conda
environment builds its image automatically. Archive execution, archive pinning,
manual pack/cache commands, per-job environment overrides, and legacy activation
have been removed. Existing SIF projects reactivate and reuse their images;
legacy archive configurations require a fresh project initialization.

The small HTCondor pools at `dev1`, `dev3`, and `dev4` passed six probes before
simplification and six after: one targeted and one automatically routed job per
pool in each run. All returned correct NumPy/PyCBC results through CondorIO,
using the bundled SIF/runtime without host Apptainer installations. CPU limits
were preserved, one image was reused, and all cache leases were released.
No host configuration changes, holds, or manual recovery were required.
The empty test manager was stopped after validation. All 50 tests and the wheel
build pass. See [initial results](integration/dev-pools/initial-results.json) and
[SIF-only results](integration/dev-pools/sif-only-results.json).

## Remote storage correction

Enrollment accepts `--remote-dir /absolute/dedicated/project/path`; the default
is a unique directory under the remote home. The native helper now receives
`GAHP_TEMP`, `TMPDIR`, and an explicit `BLAHPD_CONFIG_LOCATION`, so its submission
and status files use that enrolled directory. Older SU BLAHP binaries ignored
the newer temporary-directory controls; a full login-node root filesystem
exposed the gap even though home storage had ample space.

This correction was integrated **after** the unchanged full workflow completed.
[Two isolated SU jobs](integration/pycbc/storage-location-regression.json) passed
with a custom enrolled path, and the native status cache was observed there.
A regression invokes the actual installed native status script. This redirects
Clusterlink's helpers; it does not relocate every internal file of a remote
scheduler or supply worker-local disk.

Earlier development failures and interventions remain documented in
[development completion evidence](integration/pycbc/sif-development-completion.json)
and Git history. One older pre-fix development run retained an orphaned cache
lease after a rejected hook translation; the fresh acceptance run did not.

## Verified SIF and project behavior

- `init --env NAME_OR_PATH` records one environment per project; activation
  enters that environment and starts its private manager without manual exports.
- Separate projects have independent scheduler identities, ports, queues and
  remote directories. One isolation job completed; another was canceled after
  stalling on a worker. Both empty test managers were stopped.
- Automatic Conda-to-SIF builds bundle a private Apptainer runtime and a base
  matching the local distribution. The image includes glibc.
- Real remote PyCBC FFT/matched-filter probes passed on both su and osg with
  glibc 2.42 and a glibc 2.38+ symbol, using the image's Python environment.
- An installed `pycbc_inspiral --version` entry point completed on su.
- The 13-node Pegasus SIF smoke workflow completed after fixing worker Python
  discovery. Its output has sum 15, sum of squares 55, and mean 3.
- A standalone OSG inspiral attempt failed before execution because its worker
  disallowed user namespaces. Its empty output is **not** a successful result.
  Both pools advertise `HasUserNamespaces`; the fresh test site uses the native
  requirement `TARGET.HasUserNamespaces =?= True`.
- All 50 tests pass after integrating the storage fix, and the installable wheel
  builds successfully. Coverage includes native submission-option preservation,
  Pegasus Python inside the SIF, and native-helper temporary storage.

The earlier full PyCBC Conda-archive run completed, but required manual
interventions. Its detailed evidence is preserved in
[the pre-SIF acceptance report](integration/acceptance-before-sif.md) and
[chronological history](integration/acceptance-history.md).

## Remaining limits

Campaigns of 20–30k jobs have not been benchmarked. Per-job SSH cache checks and staging have measurable overhead; see the bounded
[scale validation plan](TESTING.md#scale-validation-still-required).

Remote HTCondor is tested. Slurm enrollment and routing exist, but no Slurm
account has been supplied; cached delivery is Condor-only. Native Slurm extra
submission arguments are preserved for HTCondor's backend to interpret.
Clusterlink does not implement retry or automatic memory-escalation policy.

SIF execution requires compatible CPUs/kernels and unprivileged user namespaces.
A container-support advertisement alone does not guarantee unprivileged runtime
support. No remote administrator configuration is changed. Worker requirements
are ordinary Condor/Pegasus configuration, not a custom Clusterlink scheduler.

Only environment bundles are cached. Cache limits are enforced; native scheduler
staging is not a hard disk quota. Outputs require distinct basenames; directory
output transfers are unsupported. Native Job Router handles round robin and
queue limits; automatic capability discovery and cross-site failover are absent.
Interactive job access remains dependent on remote worker connectivity.

The old source environment suffered external `CaseConflict` renames. The fresh
run uses a dedicated intact clone; no global sync configuration was changed.
Local environments and raw logs are ignored by Git. No credentials are committed.
