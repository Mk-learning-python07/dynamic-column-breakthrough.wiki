# References

## How to cite

> Anand, M. (2026). *Dynamic Column Breakthrough Simulator* (version 2026.09v3)
> [computer software]. https://github.com/Mk-learning-python07/dynamic-column-breakthrough

Please also cite the underlying sources for whichever preset and theory your
result depends on — they are listed below, and the preset and model sources a run
used are repeated in its exported report.

## Sources

**Theory**

- Ruthven, D.M. (1984). *Principles of Adsorption and Adsorption Processes*.
  Wiley. ISBN 978-0-471-86606-0.
- Wilkins, N.S., Rajendran, A. & Farooq, S. (2021). Dynamic column breakthrough
  experiments for measurement of adsorption equilibrium and kinetics.
  *Adsorption* **27**, 397–422. doi:10.1007/s10450-020-00269-6
- Wilkins, N.S., Sawada, J.A. & Rajendran, A. (2022). Quantitative microscale
  dynamic column breakthrough apparatus for measurement of unary and binary
  adsorption equilibria on milligram quantities of adsorbents. *Ind. Eng. Chem.
  Res.* **61**(20), 7032–7051. doi:10.1021/acs.iecr.2c00115 — the working
  equations behind the measured $q^{\ast}$ in Experimental Validation.

**Correlations and mixture equilibrium**

- Myers, A.L. & Prausnitz, J.M. (1965). Thermodynamics of mixed-gas
  adsorption. *AIChE J.* **11**(1), 121–127. doi:10.1002/aic.690110125 — IAST.
- Glueckauf, E. (1955). Theory of chromatography. Part 10 — Formulae for
  diffusion into spheres and their application to chromatography. *Trans.
  Faraday Soc.* **51**, 1540–1551. doi:10.1039/TF9555101540 — the LDF
  approximation.
- Wakao, N. & Funazkri, T. (1978). Effect of fluid dispersion coefficients on
  particle-to-fluid mass transfer coefficients in packed beds. *Chem. Eng. Sci.*
  **33**(10), 1375–1384. doi:10.1016/0009-2509(78)85120-3 — film coefficient.
- Edwards, M.F. & Richardson, J.F. (1968). Gas dispersion in packed beds.
  *Chem. Eng. Sci.* **23**(2), 109–123. doi:10.1016/0009-2509(68)87056-3
- Fuller, E.N., Schettler, P.D. & Giddings, J.C. (1966). A new method for
  prediction of binary gas-phase diffusion coefficients. *Ind. Eng. Chem.*
  **58**(5), 18–27. doi:10.1021/ie50677a007
- Ergun, S. (1952). Fluid flow through packed columns. *Chem. Eng. Prog.*
  **48**(2), 89–94.
- Yagi, S. & Kunii, D. (1957). Studies on effective thermal conductivities in
  packed beds. *AIChE J.* **3**(3), 373–381. doi:10.1002/aic.690030317

**Materials and isotherms**

- Haghpanah, R., Majumder, A., Nilam, R., Rajendran, A., Farooq, S., Karimi, I.A.
  & Amanullah, M. (2013). Multiobjective optimization of a four-step adsorption
  process for postcombustion CO₂ capture via finite volume simulation.
  *Ind. Eng. Chem. Res.* **52**(11), 4249–4265. doi:10.1021/ie302658y
- Wilkins, N.S. & Rajendran, A. (2019). Measurement of competitive CO₂ and N₂
  adsorption on Zeolite 13X for post-combustion CO₂ capture.
  *Adsorption* **25**(2), 115–133. doi:10.1007/s10450-018-00004-2
- Wilkins, N.S., McKinnon, D.M., Nguyen, T.T.T., Pai, K.N., Chachra, G., Song, P.,
  Lotfollahzade Moghaddam, A., Toy, R. & Rezaei, S. (2025). An explicit dual-site
  BET isotherm model for the prediction of nonideal competitive and cooperative
  adsorption equilibrium. *Industrial & Engineering Chemistry Research*.
  doi:10.1021/acs.iecr.5c02627 — the DSBET isotherm.
- Dantas, T.L.P., Luna, F.M.T., Silva, I.J., Torres, A.E.B., de Azevedo, D.C.S.,
  Rodrigues, A.E. & Moreira, R.F.P.M. (2011). Carbon dioxide–nitrogen separation
  through adsorption on activated carbon in a fixed bed.
  *Chem. Eng. J.* **169**(1–3), 11–19. doi:10.1016/j.cej.2010.08.026
- Rajagopalan, A.K., Avila, A.M. & Rajendran, A. (2016). Do adsorbent screening
  metrics predict process performance? *Int. J. Greenhouse Gas Control* **46**,
  76–85. doi:10.1016/j.ijggc.2015.12.033
- Nguyen, T.T.T., Lin, J.-B., Shimizu, G.K.H. & Rajendran, A. (2022). Separation
  of CO₂ and N₂ on a hydrophobic metal organic framework CALF-20.
  *Chem. Eng. J.* **442**, 136263. doi:10.1016/j.cej.2022.136263

**Numerics**

- Hindmarsh, A.C. et al. (2005). SUNDIALS: suite of nonlinear and
  differential/algebraic equation solvers. *ACM Trans. Math. Softw.* **31**(3),
  363–396. doi:10.1145/1089014.1089020
- Gardner, D.J. et al. (2022). Enabling new flexibility in the SUNDIALS suite.
  *ACM Trans. Math. Softw.* **48**(3). doi:10.1145/3539801
- Demmel, J.W., Gilbert, J.R. & Li, X.S. (1999). *SuperLU_MT Reference Guide*.
- Randall, C. (2024). *scikit-sundae*. https://pypi.org/project/scikit-sundae/
- Virtanen, P. et al. (2020). SciPy 1.0: fundamental algorithms for scientific
  computing in Python. *Nature Methods* **17**, 261–272.
  doi:10.1038/s41592-019-0686-5
- Harris, C.R. et al. (2020). Array programming with NumPy. *Nature* **585**,
  357–362. doi:10.1038/s41586-020-2649-2

**Fallback integrators** (SciPy `solve_ivp`, used only when CVODE does not
converge; the integrator used is stated per run).

- Petzold, L. (1983). Automatic selection of methods for solving stiff and
  nonstiff systems of ordinary differential equations. *SIAM J. Sci. Stat.
  Comput.* **4**(1), 136–148. doi:10.1137/0904010 — the Adams/BDF switching
  strategy LSODA implements.
- Hindmarsh, A.C. (1983). ODEPACK, a systematized collection of ODE solvers.
  In *Scientific Computing* (IMACS Transactions on Scientific Computation,
  Vol. 1), 55–64. North-Holland. — the package LSODA comes from.
- Byrne, G.D. & Hindmarsh, A.C. (1975). A polyalgorithm for the numerical
  solution of ordinary differential equations. *ACM Trans. Math. Softw.*
  **1**(1), 71–96. doi:10.1145/355626.355636
- Shampine, L.F. & Reichelt, M.W. (1997). The MATLAB ODE suite. *SIAM J. Sci.
  Comput.* **18**(1), 1–22. doi:10.1137/S1064827594276424 — the variable-order
  BDF formulation SciPy's `BDF` follows.

---

Developed by **Muthukrishnan Anand**, with the assistance of Claude (Anthropic).

Bug reports and questions: please open an
[issue](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/issues).
