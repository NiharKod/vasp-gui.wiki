### Documentation for `main.py`

#### Overview
`main.py` is a PyQt5-based graphical user interface (GUI) application that facilitates the setup and execution of VASP calculations on an HPC cluster using SLURM. The application consists of a splash configuration window and a main window for selecting required files and running calculations.

---

### Classes

#### `SplashWindow(QWidget)`
**Purpose:**
- Provides an initial configuration window for users to specify HPC job parameters.

**Key Components:**
- Allocation type selection (`QComboBox`)
- Queue/partition selection (`QComboBox`)
- Number of nodes (`QSpinBox`)
- Number of tasks (`QSpinBox`)
- Time requested (`QSpinBox`)
- Start button to proceed to the main application

**Methods:**
- `get_inputs() -> dict`: Retrieves the selected configuration values as a dictionary.

---

#### `SimpleApp(QWidget)`
**Purpose:**
- Main application window for file selection, pseudopotential configuration, and execution of calculations.

**Key Components:**
- Toggle checkbox to switch between file selection and manual mode (`QCheckBox`)
- File selection buttons for INCAR, POTCAR, and POSCAR files (`QPushButton`)
- List widget for selecting pseudopotentials (`QListWidget`)
- Fields for manual lattice parameter, atom type, and atom count input (`QLineEdit`)
- Button to finalize pseudopotential selection (`QPushButton`)
- Button to execute calculations (`QPushButton`)

**Methods:**
- `toggle_mode()`: Switches between manual mode and file selection mode.
- `check_all_files_selected()`: Checks if the required input files are selected.
- `on_clickIncar()`: Opens a file dialog to select an INCAR file.
- `on_clickPoscar()`: Opens a file dialog to select a POSCAR file.
- `on_clickPotcar()`: Opens a file dialog to select a POTCAR file.
- `finalize_selection()`: Finalizes the pseudopotential selection and builds the POTCAR file.
- `build_potcar(potential_list)`: Calls the `build_potcar` function to generate a POTCAR file.
- `set_config(config)`: Stores the HPC job configuration settings.
- `run_calculations()`: Runs VASP calculations using the provided configuration and selected files.

---

### `main()` Function
**Purpose:**
- Initializes and runs the PyQt5 application.
- Displays the `SplashWindow` for initial configuration.
- Transfers configuration settings to `SimpleApp` upon user confirmation.
- Executes the event loop.

**Workflow:**
1. `QApplication` instance is created.
2. `SplashWindow` is initialized and displayed.
3. Upon clicking "Start Main Window," configuration settings are retrieved and passed to `SimpleApp`.
4. `SimpleApp` opens, allowing file selection and execution of calculations.
5. The event loop runs until the user exits.

---

### Dependencies
- `PyQt5.QtWidgets` for GUI components.
- `PyQt5.uic` for loading `.ui` files.
- `sys`, `os` for file and system operations.
- `run_calculations.Calculations` for running VASP calculations.
- `create_potcar.build_potcar` for POTCAR file generation.

---

### Usage
To run the application, execute the following command in a terminal:
```bash
python main.py
```
Ensure that the required `.ui` file (`gui.ui`) and VASP-related scripts are in the appropriate directory.

