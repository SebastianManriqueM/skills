# Applications and programming environments

Run workload commands below inside an appropriate compute allocation. Use the
batch header in the Slurm reference; these snippets do not independently submit
jobs. Module names with versions are documented examples to verify with
`module spider` on the target cluster, not guaranteed current installations.

## PLEXOS

Sources: [Setup](https://natlabrockies.github.io/HPC/Documentation/Applications/Plexos/setup_plexos/)
and [Running models](https://natlabrockies.github.io/HPC/Documentation/Applications/Plexos/run_plexos/).

1. Confirm PLEXOS version, XML path, exact model name, input-data paths, output
   directory, solver configuration, and whether noninteractive authentication is
   required. Use a copy of the input database in a unique run directory.
2. Check `module spider plexos` and `module show plexos/VERSION`.
   The documented combinations include:

   | PLEXOS module | Packaged Gurobi |
   | --- | --- |
   | `plexos/9.000R09` | 9.5.1 |
   | `plexos/9.200R06` | 10.0.2 |
   | `plexos/11.000R01` | 11.0.2 |

   NLR documents Gurobi as the supported solver for this PLEXOS workflow.
   Keep the packaged combination; do not substitute a newer standalone Gurobi
   library. Inspect module dependencies before loading an additional solver
   module. Do not assume the standalone Gurobi license pool applies to PLEXOS.
3. Follow the setup page for the user-local
   `~/.config/PLEXOS/EE_reg.xml` license-server configuration. The documented
   service is `plexos.hpc.nlr.gov`, port `8888`; verify current instructions.
   Do not overwrite an existing configuration or commit it to the repository.
4. Load the verified module and run from the prepared directory:

   ```bash
   module load plexos/9.200R06
   : "${PLEXOS:?The PLEXOS module must define PLEXOS}"
   "$PLEXOS/PLEXOS64" -n "model.xml" -m "EXACT_MODEL_NAME"
   ```

   This is a launch skeleton, not a fully authenticated unattended recipe.
   Some releases require a local PLEXOS account at each run; a batch job cannot
   answer a prompt. Configure the currently approved noninteractive mechanism
   with HPC support. Do not copy shared credentials from documentation or embed
   passwords in source, shell history, Slurm options, or logs. Command-line
   password arguments may also be visible in process listings.
5. Set solver threads/concurrent simulations in the model/application settings
   to fit the allocation. `OMP_NUM_THREADS` alone does not guarantee a solver
   thread limit. One solver run is not automatically an MPI workload.
6. A Conda/R environment is optional for preprocessing/postprocessing, not a
   prerequisite for simply running a PLEXOS XML database. Older compiler/R setup
   recipes must be checked against the current OS.
7. Verify application termination, model/scenario names, solver status, and
   requested solution artifacts. PLEXOS can change XML schema versions at run
   time and results can vary across releases; preserve the original input.

For many models, use a manifest and an array with unique output directories and
license-aware concurrency. On a license failure, report it explicitly; retry
only recognized transient failures with bounded attempts, not every nonzero exit.
Some PLEXOS output mixes encodings; inspect the file first and use a separate
converted copy, e.g. `iconv -f UTF-16 -t UTF-8 input.log > readable.log` only when
UTF-16 is the correct source encoding.

## MATLAB

Sources: [Batch](https://natlabrockies.github.io/HPC/Documentation/Applications/Matlab/batch/),
[Interactive](https://natlabrockies.github.io/HPC/Documentation/Applications/Matlab/interactive/),
and [Parallel toolbox](https://natlabrockies.github.io/HPC/Documentation/Applications/Matlab/parallel/).

```bash
module spider matlab
module load matlab/VERIFIED_VERSION
matlab -nodisplay
```

For unattended work with a modern release supporting `-batch`, use this
adaptation in the batch script:

```bash
matlab -batch "my_analysis"
```

`my_analysis.m` must be on the MATLAB path or in the working directory. `-batch`
terminates automatically and propagates an error status; verify its availability
for the selected release. The NLR examples use `-nodisplay -r`; if using that
older style, explicitly handle errors with a nonzero exit and exit on success,
rather than leaving an unattended session open.

- Use FastX/DAV or the documented X11 allocation route for GUI work.
- MATLAB and each toolbox have independent licenses. NLR warns that scheduler
  allocation does not guarantee MATLAB/PCT license availability and recommends
  compiled MATLAB batch applications where feasible. Compilation and toolbox
  eligibility still need verification.
- For a local Parallel Computing Toolbox pool, use one node and limit workers
  to the allocated CPUs, accounting for the client and any worker-side threads.
  Do not start a default full-node pool inside a small shared allocation.
- The NLR PCT guide warns against specifying task counts for interactive PCT
  sessions. Start with a whole-node request such as
  `salloc -A YOUR_ALLOCATION -N 1 -t 00:30:00`, without task-count flags.
  This PCT-specific advice differs from the general threaded-job template.
- A local `parpool` does not span nodes merely because Slurm allocated more
  than one. Multi-node MATLAB needs an explicitly supported configuration.

For Gurobi within MATLAB, load compatible MATLAB and Gurobi modules and add the
documented MATLAB interface:

```matlab
grb = getenv('GRB_MATLAB_PATH');
assert(~isempty(grb), 'Load the compatible Gurobi module first.');
addpath(grb);
```

Include the standalone Gurobi license request when that is the interface in use.

## Gurobi

Source: [Gurobi](https://natlabrockies.github.io/HPC/Documentation/Applications/gurobi/).

For standalone Gurobi jobs, add to the batch header:

```bash
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --licenses=gurobi@slurmdb:1
```

For an interactive standalone Gurobi session, request the token at allocation:

```bash
salloc -A YOUR_ALLOCATION -p shared -N 1 -n 1 -c 8 \
    --mem=32G -t 00:30:00 -L gurobi@slurmdb:1
```

Then load a verified module. Example command-line solve:

```bash
module load gurobi/VERIFIED_VERSION
gurobi_cl -t
gurobi_cl Threads="$SLURM_CPUS_PER_TASK" ResultFile=solution.sol model.mps
```

`gurobi_cl -t` is the documented license-availability check, not a solve.
`gurobi.sh` opens the interactive shell. For Python, activate a compatible
environment with `gurobipy` and set its `Threads` parameter explicitly.

The docs describe a finite pool with usage restrictions and an explicit Slurm
license-request requirement. Confirm current counts/eligibility rather than
assuming every token is usable for every project. Request tokens for actual
concurrent licensed instances, not one token per CPU thread.

**Interface exceptions:** GAMS has its own bundled Gurobi interface/license.
NLR says to load `gams`, not the standalone `gurobi` module, for that workflow.
PLEXOS likewise needs its packaged solver combination and its own verified
licensing setup. Do not mix these stacks.

## IPOPT and HSL

Sources: [IPOPT](https://natlabrockies.github.io/HPC/Documentation/Applications/ipopt/)
and [IDAES solvers](https://natlabrockies.github.io/HPC/Documentation/Applications/idaes_solvers/).

Prefer the prebuilt CPU-node IDAES solver modules over a custom build:

```bash
module spider idaes_solvers
module show idaes_solvers/3.4.0-netlib-lapack
module load idaes_solvers/3.4.0-netlib-lapack
command -v ipopt
ipopt --version
```

The docs also list Cray LibSci and Intel MKL variants. Select one compatible
stack, not all variants together. IDAES solvers are documented for Kestrel CPU
nodes, not GPU nodes. IPOPT is a nonlinear optimizer; allocating a GPU does not
make this CPU build GPU-enabled.

- The documented HSL-enabled build provides MA27, MA57, and MA97. MA27 is serial,
  MA57 benefits from threaded BLAS, and MA97 targets larger sparse problems.
  Benchmark with the actual model; more threads need not be faster.
- Select the linear solver through the actual modeling interface or IPOPT
  options (for example `linear_solver ma97` in an appropriate `ipopt.opt`).
  Confirm that the loaded build really includes the requested solver.
- Loading a module does not automatically make a Python or Julia package use
  its library instead of a bundled binary. Verify the executable/library path
  used by Pyomo, `cyipopt`, or `Ipopt.jl` and follow that package's current
  supported configuration.
- If a custom build is necessary, build on an allocated node of the target
  architecture, honor HSL access terms, and keep compatible BLAS/LAPACK and
  integer ABIs. The NLR custom-build page contains older Julia integration
  snippets; do not copy them without checking the installed package API.

Verify a small solve and its termination status before scaling.

## Xpress

Source: [Xpress](https://natlabrockies.github.io/HPC/Documentation/Applications/xpressmp/).

```bash
groups
module spider xpressmp
module load xpressmp/VERIFIED_VERSION
optimizer
```

- Access requires membership in the `xpressmp` Unix group. If missing, contact
  `HPC-Help@nlr.gov` with the intended use and business justification; do not
  attempt to change group membership yourself.
- The documented HPC license supports **federally funded projects only**.
  Confirm eligibility before running, even if the module loads successfully.
- NLR lists LP, MIP, QP, QCQP, and second-order cone use. The page has conflicting
  broad nonlinear claims; do not promise general nonlinear support without
  verifying the deployed version and license.
- Python/Julia interfaces need compatible packages and runtime libraries after
  loading the module. Confirm the interface's actual library and license
  configuration; do not invent a Slurm Xpress license resource.
- Limit solver threads and concurrent instances to the approved resources.

## Python

Sources: [Python](https://natlabrockies.github.io/HPC/Documentation/Development/Languages/Python/),
[Conda](https://natlabrockies.github.io/HPC/Documentation/Environment/Customization/conda/),
and [RHEL9 modules](https://natlabrockies.github.io/HPC/RHEL9_upgrade/quick_start/).

Discover the installed distribution first; RHEL9 guidance names `miniforge3`,
while older application pages show `conda`. Prefer an existing project environment.
Create one only when requested; choose the Python version from project requirements.
Example one-time creation inside an interactive allocation after resolving paths:

```bash
module load miniforge3/VERIFIED_VERSION
source "$(conda info --base)/etc/profile.d/conda.sh"
export CONDA_PKGS_DIRS=/projects/YOUR_ALLOCATION/YOUR_USER/conda-pkgs
conda create --prefix /projects/YOUR_ALLOCATION/YOUR_USER/envs/analysis \
    --override-channels --channel conda-forge python=YOUR_PYTHON_VERSION
```

Use approved channels and project dependency manifests/lockfiles. Do not install
into the system Python or run `pip` against an unidentified interpreter.
Keep durable environments on project storage, not purgeable scratch or a crowded
home directory. Set cache variables after loading the module because the module
may override Conda configuration.

In the batch template, replace its module/load and launch section with:

```bash
module load miniforge3/VERIFIED_VERSION
source "$(conda info --base)/etc/profile.d/conda.sh"
conda activate /projects/YOUR_ALLOCATION/YOUR_USER/envs/analysis
python --version
command -v python
export OMP_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export MKL_NUM_THREADS=1
srun --ntasks=1 --cpus-per-task="$SLURM_CPUS_PER_TASK" python -u analysis.py
```

The one-thread BLAS settings suit process-parallel workloads; the application must
explicitly bound workers by `SLURM_CPUS_PER_TASK`. A serial script needs one CPU,
not the template's eight. For a single threaded numerical workload, deliberately
choose appropriate BLAS/OpenMP limits instead.

Do not create/resolve environments afresh in every array element. Record
`python -m pip freeze` or the environment lock alongside outputs when appropriate.
For MPI, use a compatible site MPI plus `mpi4py`; for Dask, configure workers
inside allocated resources. Neither `srun -n N python serial.py` nor requesting
more nodes automatically distributes work safely. Follow the NLR Jupyter route
for notebooks rather than starting heavy notebooks on a login node.

## Julia

Sources: [Installation](https://natlabrockies.github.io/HPC/Documentation/Development/Languages/Julia/julia_install/)
and [Parallel computing](https://natlabrockies.github.io/HPC/Documentation/Development/Languages/Julia/julia_parallel/).

Prefer the provided module and a project with `Project.toml` and `Manifest.toml`.
Install/instantiate packages once, with authorization, on a suitable compute node:

```bash
module spider julia
module load julia/VERIFIED_VERSION
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'
```

For a one-task threaded application, use the threaded batch resource shape:

```bash
module load julia/VERIFIED_VERSION
export JULIA_NUM_THREADS="$SLURM_CPUS_PER_TASK"
export OPENBLAS_NUM_THREADS=1
export OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1
srun --ntasks=1 --cpus-per-task="$SLURM_CPUS_PER_TASK" \
    julia --project=. --threads="$SLURM_CPUS_PER_TASK" analysis.jl
```

These settings avoid multiplying BLAS/OpenMP pools inside Julia threads; tune
deliberately for BLAS-heavy or solver-heavy applications. Verify the environment:

```bash
julia --project=. -e 'using LinearAlgebra; println(VERSION); println(Threads.nthreads()); println(BLAS.get_num_threads())'
```

- Code must actually use threading, for example `Threads.@threads`, to benefit.
  Solver thread limits are separate from Julia's thread count.
- `Distributed` workers and MPI.jl need an explicit allocation-aware launch and
  compatible runtime. Do not start unmanaged workers on unallocated machines or
  assume `julia -p` spans nodes.
- Do not share architecture-specific custom Julia builds or incompatible
  precompiled/native dependencies between Kestrel CPU and GPU node types.
- Avoid simultaneous package installation/precompilation in job arrays. Consider
  an approved project-backed `JULIA_DEPOT_PATH` if the depot exceeds home quota;
  preserve needed depot entries and configure it before package installation.
- Loading Gurobi, Xpress, or IPOPT modules does not by itself configure JuMP
  packages. Verify current package-specific bindings, solver version, library
  path, license access, and a small solve before launching the production model.
