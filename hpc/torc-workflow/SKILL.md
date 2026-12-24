---
name: torc-workflow
description: "Use when: installing, configuring, authoring, submitting, monitoring, recovering, or documenting Torc workflows on Slurm; creating Torc YAML specifications; starting torc-server; configuring TORC_API_URL; running r2x translations or PLEXOS simulations through Torc; handling Torc SQLite state, Slurm allocations, job logs, retries, or workflow output files."
argument-hint: "Describe the workload, source workflow path, Slurm account/profile, inputs, outputs, and whether this is a new submission, rerun, or recovery."
---

# Torc Workflow Operations

## Outcome

Create a reproducible Torc workflow that is valid for the installed Torc CLI,
can be reached from Slurm compute nodes, writes runtime state outside source
files, and has a clear monitoring and recovery path.

Use this skill for any Torc-managed workload in this repository, including
r2x translations and future PLEXOS simulations. Keep workload-specific source
YAML, scripts, runtime database, generated scheduler files, and logs in a
dedicated subdirectory of `pcm/torc/`. The r2x translation workload is located
at `pcm/torc/translations/`.

## Preflight

Before editing or submitting, resolve these requirements:

1. Workload: command to run, inputs, expected stable output, and completion
   criterion.
2. Matrix: parameter names and values; expected job count is the Cartesian
   product of the parameter arrays.
3. Resources: CPUs, memory, per-task runtime, Slurm account, and HPC profile.
4. State location: one writable runtime directory for the Torc SQLite database,
   server logs, scheduler artifacts, and job runner output.
5. Connectivity: a server hostname and port reachable from login and compute
   nodes. `localhost` is invalid when Slurm jobs run on other nodes.

Do not submit if an existing completion marker would cause a corrected job to
be skipped, if the output path is ambiguous, or if the server cannot be reached
from a compute node.

## Install Torc

Torc is a Rust package. Do not use the unrelated Python package named `torc`.
Install the client, API server, and Slurm runner with Cargo:

```bash
SQLX_OFFLINE=true cargo install --force torc --features "server-bin,slurm-runner"
export PATH="$HOME/.cargo/bin:$PATH"
which torc torc-server
torc --version
```

`SQLX_OFFLINE=true` is required in this environment so Cargo uses Torc's bundled
SQLx query metadata. Ensure `$HOME/.cargo/bin` is available on Slurm compute
nodes, either through `~/.bashrc` or the job environment.

Optional dashboard and MCP features:

```bash
SQLX_OFFLINE=true cargo install --force torc --features "server-bin,mcp-server,dash,slurm-runner"
```

## Start a Reachable Server

Start one persistent `torc-server` before creating or managing workflows. For
the r2x translation workload:

```bash
mkdir -p pcm/torc/translations/output
torc-server run \
  --host kl2.hsn.cm.kestrel.hpc.nlr.gov \
  --port 8080 \
  --database pcm/torc/translations/torc.sqlite \
  --log-dir pcm/torc/translations/output
```

Run the server in `tmux` or a persistent terminal. Every client terminal and
Slurm runner must use the routeable endpoint:

```bash
export TORC_API_URL=http://kl2.hsn.cm.kestrel.hpc.nlr.gov:8080/torc-service/v1
torc workflows list
```

To relocate a live server database, stop `torc-server` cleanly first. Move the
main database and its `-wal` and `-shm` sidecars together, then restart the
server with the new `--database` path. Never move an active SQLite database.

## Author Source Workflow YAML

Use the installed Torc `0.40` list-based schema. Keep the source YAML separate
from generated scheduler YAML. A complete source workflow follows this shape:

```yaml
name: workload-name
description: Short workload description.
project: pcm-gulf-26
metadata:
  input_root: /absolute/path/to/inputs
  output_base: /absolute/path/to/outputs

resource_requirements:
  - name: workload_resources
    num_cpus: 1
    memory: 30g
    runtime: PT20M

slurm_defaults:
  account: gulfts

files:
  - name: completion_{case}_{year}
    path: /absolute/path/to/outputs/{case}_{year}/.complete
    parameters:
      case: [case_a, case_b]
      year: [2035, 2050]

jobs:
  - name: workload_{case}_{year}
    resource_requirements: workload_resources
    invocation_script: |
      cd /absolute/path/to/repository
      source .venv/bin/activate
    command: >-
      /absolute/path/to/python /absolute/path/to/worker.py
      --case {case} --year {year}
    parameters:
      case: [case_a, case_b]
      year: [2035, 2050]
    output_files:
      - completion_{case}_{year}
```

Rules:

- Use a list for `resource_requirements`, `files`, and `jobs`.
- Use `num_cpus` and ISO 8601 runtimes such as `PT20M`.
- Declare only stable output artifacts, preferably a marker written after the
  workload succeeds.
- Use absolute paths inside worker commands so Slurm runners do not depend on
  the submitter's current directory.
- Keep the source workflow reviewable. Do not hand-edit generated
  `*.slurm.yaml` files.
- Validate parameter expansion. For five cases, two solve years, and one weather
  year, expect $5 \times 2 \times 1 = 10$ jobs.

## r2x Translation Conventions

For ReEDS-to-PLEXOS, use:

- Source workflows: `pcm/torc/translations/translate_reeds*.yaml`
- Task helper scripts: `pcm/torc/translations/scripts/`
- Human-maintained r2x template: `pcm/pipeline.yaml`
- Task-local rendered YAML and logs: `pcm/.runs/<campaign>/<case>/<year>/`
- Stable output: `pcm/dbs/<case>_<solve_year>_<weather_year>/.r2x-complete`

The worker writes an immutable rendered pipeline per tuple. A source workflow
using `--resume` skips a tuple when its completion marker exists. To rerun after
changing `pcm/pipeline.yaml`, use a fresh `--run-root` and `--force`; retain a
dated rerun source YAML so the submission is auditable.

## Validate Before Creating Workflows

Run the narrowest checks first:

```bash
torc create --dry-run pcm/torc/translations/translate_reeds.yaml
torc slurm generate --account gulfts --profile kestrel --dry-run \
  pcm/torc/translations/translate_reeds.yaml
r2x run pcm/pipeline.yaml translate_reeds --dry-run
.venv/bin/python -m unittest tests/test_r2x_task_workflow.py
```

For a new workload, validate the worker command locally on one representative
parameter tuple before submitting the full matrix. Confirm its expected output
and completion marker exist.

## Submit to Slurm

With `TORC_API_URL` set, create the source workflow and then generate/submit
Slurm allocations:

```bash
torc create pcm/torc/translations/translate_reeds.yaml

# Replace <workflow-id> with the ID reported by `torc create`.
torc slurm regenerate <workflow-id> \
  --account gulfts \
  --profile kestrel \
  --output-dir pcm/torc/translations/output \
  --submit
```

Torc derives the allocation walltime from task runtime using a safety multiplier
of $1.5$ by default: `PT20M` requests a 30-minute allocation. If initialization
defers allocations, rerun the exact `torc slurm regenerate <workflow-id>
--submit` command with the same `--output-dir`.

Use the workload's dedicated output directory every time. If omitted, Torc
creates `torc_output/` at the repository root.

## Monitor and Recover

```bash
export TORC_API_URL=http://kl2.hsn.cm.kestrel.hpc.nlr.gov:8080/torc-service/v1
torc workflows list
torc jobs list <workflow-id>
torc slurm list <workflow-id>
squeue -j <slurm-job-id-1>,<slurm-job-id-2>
```

Interpretation:

- `ready`: the job is waiting for a runner or a queued allocation.
- `running`: the job has been claimed by a compute-node runner.
- `completed`: the command succeeded and its declared stable output exists.
- `failed`: inspect task-local `stderr.log`, `task-output.json`, and the Torc
  runner log in the workload output directory.

For a corrected rerun, do not overwrite the prior task metadata. Use a unique
run root, remove or supersede the old completion marker with `--force`, create a
new Torc workflow, and submit it. Use `torc cancel --no-prompts <workflow-id>`
to stop an active campaign before changing its submission plan.

## Runtime Artifacts and Git

Torc creates a SQLite database, WAL/SHM sidecars, allocation logs, runner logs,
environment captures, and empty `.o`/`.e` files. The per-job files are normal:
the translation wrapper redirects r2x output to task-local logs, so Torc's own
stdio captures can be empty.

Ignore runtime paths, but version source YAML, worker scripts, tests, and
tutorials. Current translation ignore patterns are:

```gitignore
pcm/.runs/
pcm/torc/translations/output/
pcm/torc/translations/*.sqlite
pcm/torc/translations/*.sqlite-*
pcm/torc/translations/*.slurm.yaml
torc_output/
```

For a future PLEXOS workload, create a parallel directory such as
`pcm/torc/plexos/` and add workload-specific runtime ignore rules. Do not mix
its database or logs with translations.

## Completion Checklist

Before reporting a workflow complete, verify:

1. `torc create --dry-run` and `torc slurm generate --dry-run` pass.
2. The server is reachable through `TORC_API_URL` from the intended Slurm path.
3. The expected job count is present in `torc jobs list <workflow-id>`.
4. Slurm allocations are visible in `squeue` after submission.
5. Each task is `completed`, with its expected output and completion marker.
6. Source/docs changes pass `git diff --check`; runtime files remain ignored.