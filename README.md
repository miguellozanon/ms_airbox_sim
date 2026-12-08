# MS9 Airbox CFD Optimization & Simulation Panel

Parametric CAD, Design of Experiments (DoE), Bayesian optimization, and OpenFOAM CFD simulation pipeline for the **MOTO-MAQLAB-UC3M** **MotoStudent IX (MS9)** prototype motorcycle intake airbox.

A lightweight local web dashboard runs on **Windows** (Python standard library, port `8780`) with an interactive **Three.js** 3D geometry viewer, while parametric CAD generation (**CadQuery**), meshing (`snappyHexMesh`), and steady-state RANS CFD solving (**OpenFOAM**, *k-ω* SST) execute automatically in **WSL Ubuntu 24.04**.

## Key Features

- **Parametric Airbox Geometry (`app/geom.py`, `app/conducto.py`):** Automated CadQuery generation of plenum, intake duct, and runner geometries exported to STL/STEP in both airbox and motorcycle coordinate frames.
- **Automated OpenFOAM Workflow (`app/runcase.py`, `app/template/`, `app/ofpost.py`):** Reproducible `blockMesh` + `snappyHexMesh` meshing and fixed-decomposition MPI RANS solving, with automated pressure-drop and flow-uniformity post-processing (`app/metrics.py`).
- **DoE & Bayesian Optimization (`app/doe.py`, `app/optim.py`, `app/estudio.py`):** Queued case management (`cola/`) supporting design-of-experiments sweeps and Bayesian optimization to minimize total intake pressure loss.
- **Local Web Dashboard & 3D Viewer (`app/panel.py`, `app/vista.py`, `app/static/`):** Queue monitoring, live system/WSL RAM gauges, process controls, and a Three.js viewer displaying the airbox inside the surrounding chassis, engine, fairing, and subframe STLs.
- **Resource-Aware Coexistence:** OpenFOAM runs at `nice 19` in an isolated WSL Python environment (`~/airbox_env`), detects concurrent heavy workloads (e.g., Isaac Sim / ROS 2), and throttles parallel cases without changing per-case MPI decomposition so results remain strictly comparable.

## Reference & Optimization Results

Exported geometries in [`cad/`](cad/) show the progression from the reference baseline to the Bayesian-optimized designs (same fixed 4-process MPI decomposition for mesh comparability):

| Case | Total Pressure Drop | Exported CAD (`cad/`) |
| --- | --- | --- |
| Reference baseline (`D_ref`, coarse, 295k cells) | **58.3 Pa** (36.7 Pa to throttle) | — |
| Reference variant (`variante_D_ref2`) | **57.2 Pa** | `variante_D_ref2_57.2Pa_*.{stl,step}` |
| Bayesian-optimized (base bounds) | **53.1 Pa** | `mejor_base_bayes_s1_21_53.1Pa_*.{stl,step}` |
| Bayesian-optimized (expanded bounds) | **52.1 Pa** | `mejor_ampliado_amp_bayes_s1_20_52.1Pa_*.{stl,step}` |

## Repository Structure

| Path | Description |
| --- | --- |
| `app/` | Windows web dashboard (`panel.py`, `lanzador.py`), WSL worker scripts, CadQuery geometry (`geom.py`, `conducto.py`), DoE/Bayesian optimizer (`doe.py`, `optim.py`, `estudio.py`), OpenFOAM runner/post-processing (`runcase.py`, `ofpost.py`, `metrics.py`), Three.js viewer (`static/`), and OpenFOAM case template (`template/`) |
| `cad/` | Exported baseline and Bayesian-optimized airbox STL/STEP assemblies |
| `cola/` | File-based job queue (`pendientes/`, `en_curso/`, `hechos/`, `fallidos/`, `cancelados/`), `config.json`, and runtime logs |
| `Instalar.bat` | One-time WSL setup (installs OpenFOAM and isolated Python environment `~/airbox_env`) |
| `Abrir_panel.bat` | Starts the background panel/worker and opens `http://127.0.0.1:8780` |
| `Apagar_panel.bat` | Cleanly stops the dashboard and active airbox worker processes |

## Usage (Windows + WSL Ubuntu 24.04)

1. **One-time install:** Run `Instalar.bat` (~15 min; installs OpenFOAM and Python dependencies in WSL).
2. **Launch dashboard:** Double-click `Abrir_panel.bat` (or the `Airbox MS9` shortcut) to open the local panel at `http://127.0.0.1:8780`. Closing the browser tab leaves running CFD jobs intact.
3. **Stop everything:** Use the **Shutdown** button in the web panel or run `Apagar_panel.bat`.

### Notes & Troubleshooting

- **Consistent MPI decomposition:** Keep **Processes per case** fixed (default: `4`) throughout a study—changing domain decomposition alters `snappyHexMesh` slightly (~1–3% pressure-drop variation).
- **WSL filesystem speed:** Cases are meshed and solved on the Linux filesystem (`~/ms_airbox` inside WSL) rather than `/mnt/c` for I/O performance.
- **Memory budget:** Expect ~1 GB RAM per coarse-mesh case and 3–4 GB RAM per fine-mesh case inside WSL.
- **Logs:** Check `cola/panel.log`, `cola/trabajador.log`, `cola/lanzador.log`, and `cola/mpi_test.log` if the dashboard, worker, or `mpirun` encounters an issue.
