# expDBS – Experimental Deep Brain Stimulation Data and Materials

Repository accompanying the manuscript (Frontiers in Neuroscience):

> *"Wireless lightweight implantable pulse generators enable chronic dual‑channel deep brain stimulation in rodent disease models"*

This repository contains selected data, code, and additional supplementary materials related to the experiments and analyses presented in the manuscript. More data and material may be provided upon reasonable request.

---

## Repository folder structure 

The current structure of this repository is as follows:

- **`expDBS/`**
  - **`CodeWarrior_µC_IPGsoftware/`**  
    - CodeWarrior project for the MC9S08QB4 microcontroller, including the C sources for the stimulation paradigms (20/100/130 Hz), reed-contact handling and status LED, plus the compiled project files.
  - **`Documents/`**  
    - Extended FEM simulation of the transmitting coil, supplementing Supplementary Figure 1C.
  - **`Electrode/`**  
    - Macro photograph of a stimulating electrode with its lead wire on millimetre paper, and additional electrode documentation.
  - **`LTspice_circuit_simulations/`**
    - LTspice simulation files (`.asc`, `.raw`, `.log`) of the VBE-referenced h-bridge current source, together with the exported schematic and signal images. These form the basis of Supplementary Figure 3.
  - **`Schematic&Layout/`**  
    - EAGLE schematic and board layout (`.sch`, `.brd`) of the tiny IPG, with the corresponding exported TIFF images.
  - **`Statistics&Pictures/`**
    - Statistical plots of the behavioural and histological analyses (manuscript Figures 2B, 2C and 3C) and a supplementary drawing. See the README in that folder for the mapping to the figures of the paper.
  - **`Videos/`**
    - `SupplementaryVideo1.mp4`: edited video of freely moving mice with implanted s-IPG systems from the 5 vs. 5 feasibility study (Supplementary Video 1 of the manuscript).  
  - **`README.md`**  
    - This file, describing the repository contents and usage.  

---

## Data availability policy

A selection of data, videos, or other additional material is available in this repository:  
https://github.com/RPaulat/expDBS

Further data and material may be made available upon reasonable request. Users are welcome to contact the corresponding authors via email.

---

## License and usage

Everything in this repository is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0):
https://creativecommons.org/licenses/by/4.0/

You are free to use, adapt and build on this material, including for commercial purposes, as long as you give appropriate credit by citing the publication listed below. No further restrictions apply to non-academic use.

The firmware in `CodeWarrior_µC_IPGsoftware/` is written in assembly and C for the MC9S08QB4 microcontroller and was built with CodeWarrior under Windows.

---

## Authors and contact

- **Corresponding authors**
- **Raik Paulat** – *First corresponding author*, Charité – Universitätsmedizin Berlin, Department of Neurology  
- **Leif Koschützke** – *Second corresponding author*, Charité – Universitätsmedizin Berlin, Department of Neurology; Center for Stroke Research Berlin  

---

## How to cite

If you use data or code from this repository, please cite the associated publication:

> *Wireless lightweight implantable pulse generators enable chronic dual‑channel deep brain stimulation in rodent disease models*  
> Frontiers in Neuroscience (full citation and DOI will follow after publication).

A preprint of an earlier version is available at Research Square:  
https://doi.org/10.21203/rs.3.rs-9019884/v1  
This work is licensed under a CC BY 4.0 License.

---

## Acknowledgements

We thank our institutions and funding agencies for support. Facilities and expertise from Core Facility Workshop (CWW) are also gratefully acknowledged.
