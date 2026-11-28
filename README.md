 # Shape-shift and Surf: Propulsion via Bending

This repository contains the Mathematica notebooks for all the analyses and code used to produce the figures and movies for _Shape-shift and Surf: Propulsion via Bending_.

### What do the notebooks contain?
`glider_colors.nb` and `mathematica_mplstyle.nb` define plot styles for the rest of the notebooks.

The main notebooks are

    - `glider_orientation_states.nb`: contains the relevant code to generate Fig. 2 of the main text and Fig. S1(b) of the Supplemental Material pertaining to the orientation states of the glider.
    - `glider_cone.nb`: generates the contours on the deformed cone (Fig. 3 of the main text).
    - `glider_umbilic_fig.nb`: plots the surface near the neighborhood of an elliptic and hyperbolic umbilic, the contours of constant principal curvatures, and the contours of constant absolute orientation (Fig. 4 of the main text).
    - `glider_entrapment_schematic.nb`: produces the schematic that motivates the approximate shape of the zero-energy contours (Fig. 5 of the main text).
    - `glider_umbilic_theory.nb`: notebook to test the limits of the analytical approximations for the zero-energy contours near an umbilic. This notebook produces a lot of plots and has not be optimized\footnote{Takes ~1.5 hours to run completely.}.
    - `glider_numerics_single_umbilic.nb`: solves the dimensionless equations of motion for the glider near an isolated umbilic and generates the resulting trajectories. The notebook produces Figs. 6(a), 6(b), and 7(a) of the main text, Figs. S2(a) and S2(b) of the Supplemental Material, and the frames of Movies M1, M2, and M3.
    - `glider_umbilic_hopping.nb`: solves for the complex trajectory of the glider on an ellipsoid. It produces Fig. 7(b) of the main text and the frames of Movie M4.

