---
name: nlr-hpc
description: "Use when: accessing NLR HPC (formerly NREL), requesting Kestrel compute nodes, writing or submitting Slurm sbatch scripts, opening salloc interactive jobs, monitoring jobs, managing modules or storage, or running PLEXOS, MATLAB, Gurobi, IPOPT, Xpress, Julia, or Python on NLR clusters."
---

# NLR HPC

Help users run reproducible, allocation-aware workloads on NLR HPC. Base guidance
on the [official documentation](https://natlabrockies.github.io/HPC/Documentation/),
not assumptions about a workstation or another Slurm installation.

## Load the relevant reference

- [Slurm, node requests, storage, and troubleshooting](./references/slurm.md):
  access, resource sizing, interactive sessions, batch templates, arrays,
  monitoring, transfers, and filesystem safety.
- [Applications and programming environments](./references/applications.md):
  PLEXOS, MATLAB, Gurobi, IPOPT/HSL, Xpress, Python, and Julia.

## Workflow

1. Establish the target cluster, allocation handle, working directory, command,
   software version/environment, output location, and resource needs. Ask only
   for missing information that changes the job. Do not infer the allocation
   from a username or project directory.
2. Distinguish the requested mode:
   - `salloc`: acquire resources for live work on a compute node.
   - `sbatch`: queue an unattended script.
   - `srun`: launch application tasks, usually inside an allocation.
3. Inspect the live system with the commands below when available. Otherwise,
   give commands for the user to run and label unavailable facts as unverified.
4. Choose resources for the actual parallelism. A threaded solver typically
   needs one task and several CPUs per task; independent simulations generally
   belong in an array; MPI requires an MPI-aware program and compatible runtime.
5. Load the relevant reference and produce a concrete command or script.
   Replace template placeholders with confirmed values; keep unresolved values
   explicit rather than inventing project handles, licenses, or paths.
6. Validate syntax and, on the target cluster, use `sbatch --test-only` where
   appropriate. Submit only when requested or approved. A test-only result is
   neither a queued job nor a guarantee that application licenses will work.
7. After an authorized submission, record the job ID and check its state.
   Completion requires the Slurm exit status and expected output artifacts,
   not merely successful `sbatch` output.

## Quick start: Kestrel

These are Kestrel examples, not defaults for Swift or Gila. The examples below
use 30 minutes and eight CPUs as illustrative requests, not measured needs.
The user must first have an HPC account, an authorized allocation, and the
network/MFA access required by NLR.

```bash
ssh YOUR_USER@kestrel.hpc.nlr.gov
hostname
sinfo
module spider plexos
module list
```

Request a whole CPU node for interactive work:

```bash
salloc --account=YOUR_ALLOCATION --nodes=1 --time=00:30:00
```

Request part of a shared CPU node:

```bash
salloc --account=YOUR_ALLOCATION --partition=shared \
    --nodes=1 --ntasks=1 --cpus-per-task=8 --mem=32G --time=00:30:00
```

On Kestrel, `salloc` normally places the shell on the first allocated node.
Confirm before starting substantial work:

```bash
hostname
echo "$SLURM_JOB_ID"
scontrol show hostnames "$SLURM_JOB_NODELIST"
```

Load the application there, run it, and type `exit` to release the interactive
allocation. For unattended work, use the batch template in the Slurm reference:

```bash
sbatch --test-only job.sbatch
sbatch job.sbatch
squeue -u "$USER"
```

## Non-negotiable practices

- Keep simulations, solves, heavy analysis, large builds, and intensive I/O off
  login nodes. Use compute allocations; use documented data-transfer services
  for large transfers.
- Do not actually submit, cancel, requeue, increase priority, install software,
  or edit license configuration without user authorization for that action.
  Never touch another user's jobs or data.
- Match software builds to the target architecture and OS. Kestrel CPU and GPU
  nodes differ; do not assume binaries or environments transfer between them.
- Discover modules with `module spider`, inspect with `module show`, then pin
  verified versions in production scripts. A version in the docs is an example,
  not proof that the module is currently installed.
- RHEL9 changes module names and hierarchy. Check the
  [current migration guidance](https://natlabrockies.github.io/HPC/RHEL9_upgrade/quick_start/);
  do not blindly paste older `conda`, `PrgEnv-*`, or compiler recipes.
- Request sufficient memory and realistic walltime; do not allocate GPUs or
  whole nodes for code that cannot use them. Bound application, solver, worker,
  and BLAS threads by the allocation, avoiding nested oversubscription.
- Treat licenses as separate resources. Include the documented Gurobi Slurm
  license request for standalone Gurobi; do not assume PLEXOS or GAMS uses that
  same license pool. Respect Xpress project eligibility and group access.
- Never copy credentials from documentation into scripts, chat, logs, or Git.
  Use the approved authentication process; do not print secret environments or
  enable shell tracing around credentials.
- Keep unique run directories and outputs, preserve inputs, and record modules,
  software versions, job ID, resources, and application exit status.
- Scratch and node-local data are temporary, and project storage is not a
  backup. Copy important outputs to approved persistent storage and back them up.

## Reporting

Return the command/script, where to run it, required substitutions, resource and
license rationale, monitoring commands, and output checks. Distinguish verified
execution from documentation-only preparation. For support, use
`HPC-Help@nlr.gov` with the job ID, cluster, modules, error, and minimal reproducer;
omit credentials and restricted data.

Sources reviewed on 2026-11-11. Recheck live documentation for changing partition
limits, available modules, license policies, and RHEL9 transition status.
