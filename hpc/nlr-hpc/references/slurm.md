# Slurm, node requests, and data management

## Access and discovery

Connect using the approved NLR network/VPN/SSH-gateway and MFA procedure.
An HPC account is distinct from a workstation/ITS account. See
[Getting started](https://natlabrockies.github.io/HPC/Documentation/getting_started/).
Do not disable host-key checking or prescribe an unverified gateway.

```bash
ssh YOUR_USER@kestrel.hpc.nlr.gov
hostname
pwd
groups
sinfo
sinfo -N -l
scontrol show partition
module avail
module spider python
module show MODULE/VERSION
module help MODULE/VERSION
module list
```

`module avail` reflects the currently visible hierarchy; `module spider` can
find modules that need prerequisite toolchains. Use `module load MODULE/VERSION`,
`module unload MODULE/VERSION`, or `module swap OLD NEW` deliberately.
`module purge` changes the environment; rebuild the intended stack explicitly.

### Cluster and module differences

- [Kestrel policies](https://natlabrockies.github.io/HPC/Documentation/Systems/Kestrel/Running/)
  describe standard CPU nodes with 104 cores and about 240 GB usable RAM, and
  H100 GPU nodes with 128 CPU cores and four GPUs. Larger-memory nodes also exist.
  Confirm current hardware rather than hard-coding these counts.
- Kestrel generally routes requests by resources and duration when the partition
  is omitted. Explicitly request `shared` for partial CPU-node use and `debug`
  for troubleshooting. Choose `nvme` for the documented local-disk node class.
  Avoid forcing `standard` merely because an old example does so.
- The Kestrel policy table and interactive guide disagree on the debug maximum
  (four hours versus one hour). Use a short request such as 30 minutes, check
  `scontrol show partition debug`, and do not promise a longer limit.
- [Swift](https://natlabrockies.github.io/HPC/Documentation/Systems/Swift/running/)
  and [Gila](https://natlabrockies.github.io/HPC/Documentation/Systems/Gila/running/)
  have different partitions, hardware, and GPU request conventions. Discover
  them locally; do not reuse Kestrel partition names without checking.
- Under [RHEL9](https://natlabrockies.github.io/HPC/RHEL9_upgrade/quick_start/),
  `miniforge3` replaces older Conda module names. CPE toolchains require
  `cpe-stack`; non-CPE toolchains reveal libraries after a compiler is loaded.
  Do not mix CPE and non-CPE stacks or assume legacy RHEL8 modules are supported.

## Size the allocation

| Option | Meaning and selection |
| --- | --- |
| `--account=HANDLE` / `-A` | Authorized project allocation to charge; required. |
| `--time=HH:MM:SS` / `-t` | Maximum walltime; required. `D-HH:MM:SS` includes days. |
| `--nodes=N` / `-N` | Number of machines. Request multiple nodes only if the program can use them. |
| `--ntasks=N` / `-n` | Number of processes/tasks, often MPI ranks; not a thread count. |
| `--ntasks-per-node=N` | Placement of tasks on each node. |
| `--cpus-per-task=N` / `-c` | CPUs reserved for each task's threads. |
| `--mem=32G` | Memory per node, not for the entire multi-node allocation. |
| `--mem-per-cpu=4G` | Memory per allocated CPU; use instead of `--mem`, not both. |
| `--partition=shared` / `-p` | Explicit shared CPU-node request on Kestrel. |
| `--gpus=1` | Kestrel GPU request; confirm CPU/memory needs separately. |
| `--tmp=1600000` | Minimum node-local temporary space; bare values are MB. |
| `--licenses=gurobi@slurmdb:1` / `-L` | One standalone Gurobi license token. |

An eight-thread solve normally uses `--nodes=1 --ntasks=1 --cpus-per-task=8`,
not `--ntasks=8`. Eight independent processes, each with eight threads, require
64 CPUs and may need eight solver licenses, depending on the interface.
Do not request high QoS by default: the documented Kestrel `--qos=high`
charges twice the normal allocation rate.

## Interactive allocations

Run these from the login shell after replacing `YOUR_ALLOCATION`:

```bash
# Whole CPU node.
salloc -A YOUR_ALLOCATION -N 1 -t 00:30:00

# Eight CPUs on a shared node.
salloc -A YOUR_ALLOCATION -p shared -N 1 -n 1 -c 8 --mem=32G -t 00:30:00

# Short development/debug session.
salloc -A YOUR_ALLOCATION -p debug -N 1 -t 00:30:00

# One GPU on Kestrel.
salloc -A YOUR_ALLOCATION -N 1 --gpus=1 -c 8 --mem=32G -t 00:30:00

# Two nodes for an MPI-aware application.
salloc -A YOUR_ALLOCATION -N 2 -t 00:30:00
```

These are alternatives, not commands to run consecutively inside one allocation.
Wait for the allocation; Kestrel normally opens a shell on the first assigned
compute node. Check `hostname`, `$SLURM_JOB_ID`, and
`scontrol show hostnames "$SLURM_JOB_NODELIST"`. For the two-node example, load
the application-compatible MPI stack and then launch, for example:

```bash
srun --nodes=2 --ntasks=16 --ntasks-per-node=8 ./my_mpi_program
```

`srun` does not parallelize an ordinary serial script. Some clusters require
`srun --ntasks=1 --pty bash -l` after `salloc` to enter a compute shell; first
verify that site's behavior and the allocated hostname. Do not blindly start a
nested step on Kestrel or SSH to an unallocated node.

Use `nvidia-smi` to check an allocated NVIDIA GPU. Use `exit` when finished.
For GUI work, follow the documented FastX/DAV route or, where supported, connect
with `ssh -Y YOUR_USER@kestrel.hpc.nlr.gov` then request `salloc ... --x11`.
Do not launch a heavy GUI application on a generic login node.

## Batch jobs

Create `job.sbatch` with the header before any executable statement. Replace the
account, module, executable, and sizing with confirmed workload values.
The eight-CPU shared-node template is illustrative:

```bash
#!/bin/bash
#SBATCH --job-name=my-analysis
#SBATCH --account=YOUR_ALLOCATION
#SBATCH --partition=shared
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=01:00:00
#SBATCH --output=slurm-%x-%j.out
#SBATCH --error=slurm-%x-%j.err

set -e -o pipefail
cd "$SLURM_SUBMIT_DIR"
module purge
module load APPLICATION/VERSION
module list

export OMP_NUM_THREADS="$SLURM_CPUS_PER_TASK"
srun --ntasks=1 --cpus-per-task="$SLURM_CPUS_PER_TASK" ./my_program
```

Adapt the application launch using the applications reference. The program must
actually use the CPUs requested; also set any solver-specific thread limit.
Prefer a unique working directory for each run. Batch jobs start with the
submission environment unless controlled explicitly, so load/activate everything
needed inside the script rather than relying on an interactive shell setup.

`#SBATCH` values are read by Slurm, not expanded by Bash. Do not put `$USER`,
`$HOME`, or shell variables in directives expecting expansion. Use confirmed
literal paths or command-line options. Log directories must already exist when
the job starts. `%j` is the job ID and `%x` the job name.

```bash
bash -n job.sbatch
sbatch --test-only job.sbatch
sbatch job.sbatch
```

`bash job.sbatch` and `./job.sbatch` do not submit it to Slurm. `sbatch` returning
a job ID means queued, not finished. Resource options on the `sbatch` command
line override script directives.

### Arrays and dependencies

For independent cases, adapt the template with:

```bash
#SBATCH --array=0-9%2
#SBATCH --output=slurm-%A_%a.out
#SBATCH --error=slurm-%A_%a.err
```

Replace the launch with a case-aware command, for example:

```bash
srun python -u run_case.py --case "$SLURM_ARRAY_TASK_ID"
```

The script must accept `--case`, select that case, and write distinct outputs.
`%2` limits concurrent array elements, not the total number of cases. Match this
limit to license availability and allocation capacity. Shared nodes are suitable
when each case needs only part of a node. Each element needs its own resources
and applicable license request.

For an authorized two-stage workflow, submit a dependency only after verifying
the first submission succeeded:

```bash
first_job=$(sbatch --parsable preprocess.sbatch) || exit 1
sbatch --dependency="afterok:${first_job%%;*}" solve.sbatch
```

## Monitor, diagnose, and cancel

Replace `JOB_ID` with the actual numeric ID:

```bash
squeue -u "$USER"
squeue -j JOB_ID -o "%.18i %.9P %.24j %.2t %.10M %.6D %R"
squeue --start -j JOB_ID
scontrol show job JOB_ID
sprio -j JOB_ID
sstat -j JOB_ID.batch --format=JobID,AveCPU,MaxRSS
sacct -j JOB_ID --format=JobID,JobName,State,ExitCode,Elapsed,AllocCPUS,MaxRSS
tail -n 80 slurm-my-analysis-JOB_ID.out
tail -n 80 slurm-my-analysis-JOB_ID.err
scancel JOB_ID
```

Cancel only the specific user-approved job. Accounting and live memory data can
be delayed or incomplete; inspect job steps as well as the top-level record.
Start-time estimates are not promises.

| Symptom | Next check |
| --- | --- |
| Pending: Resources/Priority | `scontrol show job`, `sprio`, realistic sizing/walltime; do not resubmit repeatedly. |
| Invalid account/held job | Confirm the allocation handle and association with HPC support. |
| License wait/failure | Verify requested license resource, module, entitlement, and interface; do not bypass limits. |
| OUT_OF_MEMORY | Inspect stderr and step `MaxRSS`; adjust memory or reduce concurrency. |
| TIMEOUT | Check walltime, checkpoints, and restart capability before resubmitting. |
| Module/ABI/import error | Compare OS, architecture, toolchain, activated environment, and pinned versions. |
| COMPLETED but missing output | Inspect application logs, actual output paths, and content; Slurm alone does not establish success. |

## Storage, quotas, and transfers

| Location | Intended use and cautions |
| --- | --- |
| `/home/$USER` | Small configuration, scripts, and source; documented 50 GB quota. Avoid large environments and runtime I/O. |
| `/projects/ALLOCATION` | Shared project data, environments, programs, and retained results; allocation-based quota. Not a backup. |
| `/scratch/$USER` | High-I/O working data; documented deletion after 28 days of inactivity. Not permanent storage. |
| `$TMPDIR` inside a job | Per-node temporary data, removed after the job; not shared across nodes. |
| Approved Mass Storage/backup destination | Preserve important data using the documented service and project policy. Verify copies. |

On nodes without a real local disk, `$TMPDIR` uses RAM. Request NVMe/local storage
when needed; do not assume `/tmp` is unlimited disk. Stage inputs per node for
multi-node work and copy outputs back before the allocation ends.

```bash
lfs quota -uh "$USER" "/home/$USER"
lfs quota -gh YOUR_PROJECT_GROUP /projects
df -h .
```

For an already approved destination, preview and then transfer:

```bash
rsync -aPn --no-g /scratch/YOUR_USER/run/ /projects/YOUR_ALLOCATION/results/run/
rsync -aP --no-g /scratch/YOUR_USER/run/ /projects/YOUR_ALLOCATION/results/run/
```

The trailing slash copies directory contents. Do not add `--delete` casually.
Avoid compression for transfers within NLR. Prefer Globus/data-transfer nodes for
large external transfers; do not saturate login nodes. Mass Storage quotas depend
on file groups; follow the service's group-ownership guidance.

## Official sources

- [Batch jobs](https://natlabrockies.github.io/HPC/Documentation/Slurm/batch_jobs/)
- [Interactive jobs](https://natlabrockies.github.io/HPC/Documentation/Slurm/interactive_jobs/)
- [Monitoring and control](https://natlabrockies.github.io/HPC/Documentation/Slurm/monitor_and_control/)
- [Job arrays](https://natlabrockies.github.io/HPC/Documentation/Slurm/job_arrays/)
- [Environment modules](https://natlabrockies.github.io/HPC/Documentation/Environment/lmod/)
- [Kestrel filesystems](https://natlabrockies.github.io/HPC/Documentation/Systems/Kestrel/Filesystems/)
- [File transfers](https://natlabrockies.github.io/HPC/Documentation/Managing_Data/Transferring_Files/)
