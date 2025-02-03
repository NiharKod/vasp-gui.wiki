Welcome to the vasp-gui docs!

## General Overview
The VASP GUI runs using Python (version >= 3.8) and and built through the PyQT5 graphical user interface. 

## Code Overview

`gui.ui` - UI file defining a Qt-based graphical interface for selecting and configuring VASP input files, including toggling manual mode, choosing pseudopotentials, specifying POSCAR parameters, and running calculations.

`main.py' - Python script implementing a PyQt5-based GUI for selecting VASP input files, configuring job parameters, and running calculations, with an initial splash screen for setting allocation and compute details.

'run_calculations.py' Helper script called in `main.py` to run calculations and start a job given the inputs from the main UI. 