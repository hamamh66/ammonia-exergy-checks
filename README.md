# Ammonia decomposition and chemical exergy

Habib Hamam · Software v1.0.0 · MIT

[Open the interactive calculator](https://hamamh66.github.io/ammonia-exergy-checks/) or download index.html and open it offline in a browser. No installation or data transfer is required.

1. Restore the published inputs. The chemical coefficient is 0.23445 and the Carnot ratio is 1.27453.
2. Set the flame temperature equal to the source temperature. Only the second quantity changes, to 1.
3. Change conversion at fixed heat duty to explore the ideal mixing bound. These are algebraic scenarios. They do not impose equilibrium or reproduce a full plant simulation.
4. Inspect the equal-input cycle comparison, heating value and validation deviations. Amber rows exceed the selected relative tolerance.

Run all cells of [Fuel_Exergy_Audit.ipynb](Fuel_Exergy_Audit.ipynb) with Python 3.9+ in Jupyter. Only the standard library is imported. Reference outputs are in results.txt. The final cell provides editable parameters and a second derivation. The 27 measured and simulated pairs are embedded in both tools and listed separately in table2.csv. The missing 350 °C / 100 bar entry is excluded.

## Sources and scope

- D. Pashchenko, [Fuel 429 (2027), 140722](https://doi.org/10.1016/j.fuel.2026.140722), Eqs. 1, 6, 8, 9 and 11, Fig. 6 and Table 2.
- M. J. Moran and H. N. Shapiro, Fundamentals of Engineering Thermodynamics, 5th ed., Wiley, 2004, Table A-26. Model II is the default. The notebook also tests Model I.

The basis is one mole of ammonia or one kilogram of initial feed as indicated. The reference temperature is 298.15 K for mixing and 298 K in the printed heat factors. A steam balance residual is an unallocated flow on the published diagram. The proportional allocation is an estimate. The calculation cannot establish the origin of the reported 23.9%.

The MIT license covers the software. Numerical observations are attributed to the source above.
