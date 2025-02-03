## Calculations Module Documentation

### Overview
This module provides a class, `Calculations`, which facilitates running VASP calculations on a high-performance computing cluster using Slurm. It manages the setup of job scripts, execution of the VASP simulation, and handling of system resources.

### Dependencies
- `os`: For handling filesystem paths and directory creation.
- `subprocess`: For executing shell commands.
- `resource`: For managing system resource limits.

---

### Class: `Calculations`
#### Description
The `Calculations` class is responsible for preparing and executing VASP simulations by setting up required input files, creating job scripts, and submitting the job using Slurm.

#### Initialization
```python
Calculations(incar, potcar, poscar, allocation_type, queue_partition, num_nodes, num_tasks, time_requested)
```
##### Parameters:
- `incar (str)`: Path to the INCAR file (VASP input parameters).
- `potcar (str)`: Path to the POTCAR file (pseudopotential data).
- `poscar (str)`: Path to the POSCAR file (atomic positions and lattice structure).
- `allocation_type (str)`: Allocation account name for the job.
- `queue_partition (str)`: Slurm queue/partition to use.
- `num_nodes (int)`: Number of nodes requested for the job.
- `num_tasks (int)`: Number of MPI tasks requested.
- `time_requested (int)`: Time limit for the job (in hours).

##### Attributes:
- `output_directory (str)`: Directory where VASP calculations will be run.
- `job_script_path (str)`: Path to the Slurm job script file.

---

### Method: `call_calculations()`
#### Description
Prepares the required job script, copies necessary input files, and submits the job using `sbatch`.

#### Implementation Steps:
1. **Set Memory Limits**: Calls `set_unlimited_memory()` to ensure memory is not restricted.
2. **Create Output Directory**: Ensures the target directory exists.
3. **Copy Input Files**: Copies INCAR, POTCAR, and POSCAR files to the output directory.
4. **Write Job Script**: Creates a Slurm job script to execute the VASP simulation.
5. **Submit Job**: Uses `sbatch` to submit the job script.
6. **Error Handling**: Catches and prints any errors that occur during execution.

#### Example Usage:
```python
calc = Calculations("incar.txt", "potcar.txt", "poscar.txt", "cda090008", "wholenode", 2, 128, 24)
calc.call_calculations()
```

---

### Function: `set_unlimited_memory()`
#### Description
Modifies the system’s memory locking limit to prevent restrictions on memory usage during execution.

#### Implementation Steps:
1. Retrieves the current memory locking limits using `resource.getrlimit`.
2. Sets both soft and hard limits to the maximum allowed value.
3. Prints the updated memory settings.

#### Example Usage:
```python
set_unlimited_memory()
```

---

### Summary
The `Calculations` class automates the process of preparing and executing VASP simulations within an HPC environment. It ensures proper file handling, job script generation, and resource management for efficient computation.

