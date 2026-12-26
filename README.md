### ISLAND (Ising Spin Lattice ANalysis and Dynamics)
ISLAND is a computational physics application designed to simulate and analyze the Ising model using Monte Carlo methods. It investigates the thermodynamic behavior of interacting spin lattices in two and three dimensions.
[![https://doi.org/10.5281/zenodo.25669416](https://doi.org/10.5281/zenodo.25669416.svg)](https://doi.org/10.5281/zenodo.25669416)
***
**Version:** 1.0.0  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** CC BY-ND 4.0  
***
### System Requirements
- Linux x86_64
- gfortran
***
### Simulation Parameters
ISLAND provides eight adjustable parameters to control the Monte Carlo simulations:
- Dimension: Selects 2D square or 3D cubic lattice.
- Lattice Size (L): Determines the number of lattice sites along each dimension.
- Initial Temperature (Ti): Sets the starting temperature.
- Final Temperature (Tf): Sets the ending temperature.
- Temperature Step (dT): Defines the temperature increment.
- Monte Carlo Steps: Determines the number of sampling sweeps at each temperature.
- Equilibration Steps: Sets the number of initial sweeps before measurements.
- Compiler: Selects the Fortran compiler (gfortran, ifort, mpif90, etc.).
***
### Output Results
ISLAND generates a data file with format `Ising_{dimension}_{timestamp}.dat`, containing nine columns: (1) inverse temperature (beta), (2) temperature (T), (3) internal energy (E), (4) magnetization (M), (5) heat capacity (Cv), (6) magnetic susceptibility (Chi), (7) acceptance rate, (8) entropy (S), and (9) Helmholtz free energy (F). The file can be directly plotted and analyzed using tools such as Gnuplot.
***
### Theory, citation, and acknowledgement
For theoretical details and the underlying physical model, please refer to the following paper:

**A. Shekaari and M. Jafari, *Theory and Simulation of the Ising Model*, [arXiv:2105.00841](https://arxiv.org/abs/2105.00841).**

Please, also cite the paper in case you use ISLAND in your research.
***
### How to run
Make the executable file runnable and launch the application:
```bash
chmod +x ISLAND.x
./ISLAND.x
```
Alternatively, right-click the `ISLAND.x` file and select **Execute** to launch the application.
***
### Author
**Ashkan Shekaari, Ph.D.**

ORCID: https://orcid.org/0000-0002-7434-467X
***
### Video Tutorial
Watch the following video to learn how to use QECTE.x:

[How_to_Run](https://github.com/ashkanshekaari/ISLAND-Ising-Spin-Lattice-ANalysis-and-Dynamics-/issues/1#issue-7298804425)
