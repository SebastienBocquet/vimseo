<!--
 Copyright 2021 IRT Saint Exupery, https://www.irt-saintexupery.com

 This work is licensed under the Creative Commons Attribution-ShareAlike 4.0
 International License. To view a copy of this license, visit
 http://creativecommons.org/licenses/by-sa/4.0/ or send a letter to Creative
 Commons, PO Box 1866, Mountain View, CA 94042, USA.
-->

# RFC — Remote execution of a model chain on a Slurm machine over SSH

> **Status of this document**: plan agreed on 2026-12-01, implementation deferred.
> Checked against `feat/gemseo-discipline-wrapping` (vimseo, `2486348e`),
> `upstream/main` (vimseo, `dc53ca18`) and `refactor/bending-model-names` (vimseo-abaqus,
> `f6ab5bb`). Target machine: `ipf7101`, on which Slurm is to be installed with the
> requirements of §5.

---

## 1. Goal

Run a VIMSEO model from a client (Windows workstation) on a remote machine scheduled by
Slurm, across vimseo and vimseo-abaqus, with two modes:

- **prod**: the remote environment is built from a tag of vimseo (and of its plugins);
- **dev**: a snapshot of the local sources is shipped to the remote machine and
  installed there, with the dependencies pinned by `uv.lock`.

Requirements stated by the user:

- live follow-up of the solver convergence (`.sta`, `.msg`) and of the job log;
- after a crash, the essential information (log, `.sta`, Abaqus diagnostic files) is
  brought back automatically, and a CLI fetches more (e.g. the `.odb`) for debugging;
- the license token check of the current `SlurmAbaqus` is kept.

## 2. Decisions

| # | Decision |
|---|---|
| D1 | **One scheduling concept, at the chain level.** The executor wraps a `Discipline` (the model `MDOChain`, or a sub-chain if ever needed). The component `JobExecutor` keeps only the *how to launch the software* role (command line, e.g. `InteractiveAbaqus`); the *where / which scheduler* role moves to the chain executor. |
| D2 | **Flat architecture ("B")**, not the nested `SSHDisciplineWrapper(SLURM(chain))` (see §3). vimseo drives SSH itself with paramiko; from GEMSEO it reuses the serialization protocol (`discipline.pckl` / `input_data.pckl` / `output_data.pckl` + `gemseo-deserialize-run`) and the `SLURM` job template. No dependency on `gemseo-ssh`. |
| D3 | **Files to bring back are declared outputs.** The collection of the field files (`FIELDS_FROM_FILE`) and of the persistent files (`_PERSISTENT_FILE_NAMES`) moves *into* the chain, so that they become outputs of the chain grammar; no ad hoc scan of a local directory after the chain. Crash diagnostics, for which no output exists, use a declared list (§4.4). |
| D4 | **`SlurmAbaqus` is removed** (direct removal, breaking change in the CHANGELOG), in the last commit, once the chain executor is validated on `ipf7101`. This removes `SlurmAbaqus`, `write_slurm_cmd`, its templates and `SlurmAbaqusUserJobSettings` (defined in both vimseo and vimseo-abaqus). |
| D5 | **`AbaqusGiseh` stays functional** (LSF on Airbus Giseh), hence `BaseJobSchedulerExecutor`, its parent, stays in vimseo. |
| D6 | The remote machine `ipf7101` provides SSH access, `uv`, Abaqus, and a CLI querying the Abaqus license server. Slurm is installed on it by the user, with the requirements of §5. |
| D7 | The vimseo dev branch starts from `upstream/main` (`github.com/vimseo/vimseo`). |

## 3. Why not `SSHDisciplineWrapper(SLURM(chain))`

The nested composition of GEMSEO works as follows (`gemseo-ssh` provides
`SSHDisciplineWrapper`, GEMSEO core provides `SLURM`):

```
CLIENT                                LOGIN NODE                          COMPUTE NODE
slurm = SLURM(chain, ...)             (pickles the chain at __init__)
ssh = SSHDisciplineWrapper(slurm, ...)
ssh.execute(inputs)
 ├ pickle(slurm) ⊃ pickle(chain), pickle(inputs) → SFTP put R/<uuid1>
 └ SSH exec, BLOCKING ─────────────►  cd R/<uuid1> && <pre_commands> &&
                                      gemseo-deserialize-run ...
                                       └ slurm.execute():
                                         mkdir jobs/<uuid2>, write pickles,
                                         render batch.sh,
                                         sbatch --wait batch.sh, BLOCKING ─►  gemseo-deserialize-run ...
                                                                              └ chain.execute(): pre → run → post
                                                                              └ output_data.pckl
                                       └ read output, write R/<uuid1>/output_data.pckl
 ├ SFTP get output_data.pckl (+ outputs_to_download)
 └ unpickle → outputs, or re-raise the remote exception
```

Its shortcomings for our requirements:

- the SSH connection stays open during the queue wait and the whole computation; a
  network drop or a local Ctrl+C loses the result and leaves an orphan job (no `scancel`);
- live follow-up needs a second connection and a path generated remotely
  (`jobs/<uuid2>`), i.e. a hack;
- a job killed by Slurm (TIMEOUT, OOM, NODE_FAIL) writes no `output_data.pckl`, so
  nothing is brought back;
- `gemseo-deserialize-run` runs twice (login node and compute node);
- `SLURM.__init__` pickles the chain immediately, so the wrappers would have to be
  rebuilt at each execution, once the job directory of the components is set.

## 4. Architecture B

```
CLIENT                                          LOGIN NODE            COMPUTE NODE
pickle(chain), pickle(inputs), batch.sh
  (GEMSEO SLURM template, rendered locally)
license token check (hook, §4.5)
SFTP put → <remote_root>/runs/<run_id>/
SSH: sbatch --parsable batch.sh ──────────────► job_id ─────────────► gemseo-deserialize-run (chain)
every N s (≈ 15 s):
  SSH : sacct -j <id> -o State                 ◄ state
  SFTP: new bytes of *.sta, *.msg, slurm-<id>.out
        → LOGGER (tail_new_lines / format_convergence_line)
at the end, whatever the state:
  SFTP get output_data.pckl (if any) + file outputs + diagnostic files
Ctrl+C → SSH: scancel <id>
```

On `ipf7101` the login node and the compute node are the same machine.

### 4.1 Integration point in vimseo

`IntegratedModel._run` calls `self._chain.execute(input_data)`
([base_integrated_model.py:671](../../src/vimseo/core/base_integrated_model.py)). It
goes through a chain executor instead: a local one by default (current behaviour), and
a Slurm-over-SSH one. The archive, the HDF5 cache and the `run_id` stay local and
unchanged. The executor sets the job directory of the components to a remote POSIX path
(`<remote_root>/runs/<run_id>/`), known in advance, before pickling.

Settings (Pydantic, `BaseSettings`): host, user, key file, `remote_root`, mode
(`prod` / `dev`), tag or local repositories, partition, `wall_time`, `ntasks`,
`cpus_per_task`, `mem_per_cpu`, `setup_cmd`, job template, polling period.

New optional extra `remote` (paramiko), imported through `import_optional()`.

### 4.2 Environments

- **prod**: remote environment `<remote_root>/envs/prod-<tag>`, created once with
  `uv venv` + `uv pip install "vimseo @ git+...@<tag>" ...`, then reused. The client must
  run the same versions (pickle: same Python, GEMSEO, numpy); the executor checks it.
- **dev**: locally, `uv build --wheel` of vimseo and of the plugins (pure Python, hence
  portable; the f2py extensions of vimseo-abaqus are a separate package), and
  `uv export --frozen --no-hashes --no-emit-package vimseo ...` from `uv.lock`. Upload
  into `<remote_root>/envs/dev-<hash>`, then `uv pip install -r requirements.txt` and
  `uv pip install --no-deps *.whl`. setuptools_scm gives a traceable version
  (`0.1.8.dev3+g2486348.d20261201`). Caveat: data files not tracked by git (e.g. a new
  JSON grammar) may be missing from the wheel.
- In both modes, the creation of an environment is guarded by `flock`: in a parallel
  DOE, each point opens its own SSH connection and its own Slurm job.

### 4.3 File outputs (D3)

Today `_collect_field_files`
([base_integrated_model.py:1090](../../src/vimseo/core/base_integrated_model.py))
scans the *local* scratch directory after the chain with the regexes of
`FIELDS_FROM_FILE`, and stores file *names* (several per field possible) as model
outputs; `_PERSISTENT_FILE_NAMES` are in no grammar. This collection moves into the
chain (end of the post-processing), the file outputs are marked as such, and the
executor downloads every file output into the local scratch job directory, where the
archive finds them unchanged.

### 4.4 Crashes

- End states: outputs present (`error_code` zero or not: an Abaqus failure is turned
  into an `error_code` by `ExternalSoftwareComponent`, without exception,
  [external_software_component.py:99](../../src/vimseo/core/components/external_software_component.py));
  remote exception with its traceback; job killed by Slurm (`sacct` state TIMEOUT,
  OUT_OF_MEMORY, NODE_FAIL, CANCELLED).
- Diagnostic files are always brought back, on success as on failure: a class attribute
  of the component, e.g. `_DIAGNOSTIC_FILE_PATTERNS = ("*.sta", "*.msg", "*.dat",
  "*.log", "*.prt")` for the Abaqus run component, plus `slurm-<id>.out`, `batch.sh`
  and `output_data.pckl`, with a size cap.
- On failure, the remote directory is kept, and `results.json` records the host, the
  remote path, the `job_id` and the environment.
- CLI `vimseo_remote status | logs | fetch | attach | cancel | clean <run_id>`, e.g.
  `vimseo_remote fetch <run_id> "*.odb"`. Finishing the archiving after an `attach` is
  left for a second version.

### 4.5 Live follow-up and license tokens

- Live follow-up: incremental SFTP reads with byte cursors, reusing `tail_new_lines`,
  `is_significant_msg_line` and `format_convergence_line` of
  [convergence_log.py](../../src/vimseo/job_executor/convergence_log.py) (small
  refactoring so that they accept a remote file opener). The sources are the
  `_CONVERGENCE_SOURCES` of the run executor plus the Slurm log.
- License tokens, two complementary mechanisms:
  - `#SBATCH --licenses=abaqus:N` (requirement S3, §5): Slurm starts a job only when
    `N` tokens of the count reserved to `ipf7101` are free, so the jobs of `ipf7101`
    do not compete with each other;
  - a pre-submission hook provided by vimseo-abaqus runs the license server CLI of
    `ipf7101` (e.g. `lmutil lmstat`) over SSH, which sees the tokens used outside
    Slurm (other users of the license server). This is the parity with `SlurmAbaqus`,
    including its weakness: the check precedes the queue wait.

### 4.6 vimseo-abaqus

- Slurm job template and settings for Abaqus: `module load` / Abaqus path, license
  server, rendering of `abaqus_v6.env` and of the MPI machines file (today done by
  `SlurmAbaqus` and `render_env_file.py`), mapping `n_cpus` → `ntasks`.
- License token hook (§4.5) and `_DIAGNOSTIC_FILE_PATTERNS` (§4.4).
- The run component keeps `InteractiveAbaqus`, which is the right launcher inside a
  Slurm allocation.

## 5. Requirements on the Slurm installation of `ipf7101`

| # | Requirement | Why | Without it |
|---|---|---|---|
| S1 | **Accounting enabled**: `slurmdbd` running, `AccountingStorageType=accounting_storage/slurmdbd`, `JobAcctGatherType=jobacct_gather/linux` (or `cgroup`). | `sacct -j <id> -o State,ExitCode` gives the final state of a job once it has left the queue, which distinguishes COMPLETED, FAILED, TIMEOUT, OUT_OF_MEMORY, NODE_FAIL and CANCELLED (§4.4). | Fall back on `squeue` while the job is queued or running, then `scontrol show job <id>`, which only remembers a finished job for `MinJobAge` seconds (default 300 s): the final state can be lost if the client polls too late. |
| S2 | **Memory enforcement through cgroups**: `ProctrackType=proctrack/cgroup`, `TaskPlugin=task/cgroup`, `ConstrainRAMSpace=yes` in `cgroup.conf`. | An out-of-memory job is reported as OUT_OF_MEMORY instead of a generic failure, and does not bring the machine down. | `mem_per_cpu` is not enforced; a memory exhaustion surfaces as an opaque crash. |
| S3 | **Abaqus license tracking**: `Licenses=abaqus:<count>` in `slurm.conf`, `<count>` being the number of tokens that `ipf7101` may use. | `#SBATCH --licenses=abaqus:N` makes Slurm start a job only when `N` tokens of this count are free, so the jobs of `ipf7101` never compete with each other for tokens (§4.5). Slurm does not query the license server: neither this local count nor a "remote" license (`sacctmgr add resource`, a count shared between Slurm clusters) sees the tokens used outside Slurm, e.g. by other users of the license server. | Pre-submission check with the license server CLI only (§4.5), subject to the queue-wait race. |
| S4 | **A named partition** (e.g. `abaqus`), with `MaxTime` large enough for the longest runs. | The executor settings target a partition and a `wall_time`. | The default partition is used; a too small `MaxTime` kills the runs with TIMEOUT. |
| S5 | **Slurm log in the job directory**: nothing to configure, `#SBATCH --output=<job dir>/slurm-%j.out` in the job template. | The log is followed live and brought back on crash (§4.4, §4.5). | — |
| S6 | **User environment**: the SSH user is a Slurm user; `uv`, Abaqus and the license server CLI are on the `PATH` of non-interactive SSH sessions and of batch jobs, or their paths are given in the executor settings (`setup_cmd`). | The commands run by the executor go through `ssh <host> <command>`, which does not read the interactive shell configuration. | Every path must be absolute in the settings. |

## 6. Feasibility checks already made

- The `MDOChain` of `BendingTestAnalytical`, `MockModel`, `MockExternalSoftware` and
  `BendingBeamFem` (Abaqus) pickles (4 to 9 kB); the first three unpickle and execute in
  a fresh process, as `gemseo-deserialize-run` would. Only the chain is pickled, not the
  model (models are not picklable).
- GEMSEO (`Serializable`) converts the `Path` attributes to pure paths at pickling and
  back at unpickling; with Python ≥ 3.12 a drive-less Windows path (`\scratch\x`) is
  restored as a POSIX path. Absolute paths with a drive (`C:\...`) are not portable:
  in the Abaqus chain the only one is the job directory, which the executor replaces by
  a remote POSIX path.

## 7. Work plan

Each step on dev branches `feat/remote-slurm-executor` of vimseo and vimseo-abaqus. The
vimseo branch starts from `upstream/main` (D7); `_run`, `archive_outputs` and
`_collect_field_files` are the same there as on `feat/gemseo-discipline-wrapping`
(checked on 2026-12-01), so no conflict is expected on the parts touched here.

1. vimseo: move the collection of the field and persistent files into the chain, as
   declared outputs (D3). Independent of the remote execution.
2. vimseo: chain executor abstraction + local executor; Slurm-over-SSH executor with
   the prod / dev modes, live follow-up, diagnostics, CLI `vimseo_remote`; extra
   `remote`; tests with paramiko mocked; changelog fragment.
3. vimseo-abaqus: Slurm template and settings, license hook, diagnostic patterns;
   `[tool.uv.sources]` pointing to the vimseo dev branch.
4. Validation on `ipf7101`, once Slurm is installed there with the requirements of §5.
5. Removal of `SlurmAbaqus` (D4), breaking change in the CHANGELOG.

Estimate: 5 to 8 days for vimseo, 2 to 3 days for vimseo-abaqus, plus the validation.

## 8. Open questions

- **Base of the vimseo-abaqus dev branch**: vimseo-abaqus has no `upstream` remote.
  `origin/master` (forge-is) is 18 commits behind `refactor/bending-model-names`, which
  adapts vimseo-abaqus to the renamed analysis nodes of vimseo; `origin/master` may
  therefore not work with `upstream/main` of vimseo. To check before branching.
- **Internet access of `ipf7101`** (PyPI, GitHub, and the private `forge-is` for
  `vimseo-dashboards`, a dependency of vimseo-abaqus). Without it, the prod mode also
  ships locally built wheels, and the third-party dependencies need a mirror or a
  wheelhouse.
- **Details of `ipf7101`**: path of Abaqus and name of its command (`abq2022hf1` in
  `SlurmAbaqus`), name and output format of the license server CLI (the parsing of
  `SlurmAbaqus` expects `lmutil lmstat`), and the Slurm choices of §5 (partition name,
  local or remote license count).
