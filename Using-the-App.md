# Using the app

## Quick start

1. Leave the default preset **Zeolite 13X — CO₂/N₂** selected. Its isotherm
   parameters are the ones measured by Wilkins & Rajendran (2019).
2. Choose **Adsorption** or **Desorption** in the sidebar.
3. Click **▶ Run Simulation**.
4. The solve runs in a separate Python process, so the page stays responsive —
   switch tabs or edit fields while it works, or click **✕ Cancel** to stop it.
5. Read the results in the **Charts**, **Mass Balance**, **Computed Params** and
   **Raw Data** tabs.

The app follows your operating system's light or dark setting on first launch
and remembers a manual choice after that — the toggle is in the header, and the
charts follow it.

A guided tour is built into the app, and the **How To Use** tab documents every
control in the sidebar.

## The tabs

**Charts.** Outlet mole fraction (the breakthrough curve itself), normalised
outlet molar flow, column temperature profiles at three fixed axial positions (25 / 50 / 75 % of
the bed) plus an optional custom probe, outlet
pressure, outlet velocity, adsorbed loading in the last cell, and wall
temperature. Every chart plots against real time or dimensionless $`\tau`$.

**Mass Balance.** Three blocks, in order of importance.

- **Reference** — the run and the equilibrium state it is judged against:
  mode, mixing rule, mass-transfer model, the integrator used,
  adsorbent mass, final bed temperature, $`q_i^{\ast}`$ at feed conditions and the
  equilibrium breakthrough times $`t_{bt,i}`$.
- **Loading, one card per component (the result).** Moles accumulated in the
  bed divided by the mass of adsorbent, against the mixture equilibrium
  loading at feed conditions. This is the comparison that says whether the run
  reproduced the isotherm. It is a completeness measure, not an error: large on
  a short run, and the fix is a longer $`t_{run}`$. Two targets
  are given — isothermal at $`T_{feed}`$ and at the bed's actual final
  temperature — because they part company once wall heat loss has moved the bed
  off feed temperature. Below 5 % the bed reached equilibrium; 5–20 % it is still
  approaching; above 20 % the run ended well short.
- **Mole conservation (supporting check).** One compact table for both
  components: $`n_{in}`$, $`n_{out}`$, $`n_{in}-n_{out}`$, the bed inventory change
  $`n_{acc}`$ (adsorbed phase plus interparticle gas $`\varepsilon c`$), and the
  closure $`|n_{in}-n_{out}-n_{acc}|/n_{ref}`$. For Component 1, which the bed
  retains, $`n_{ref}=|n_{acc}|`$. Component 2 is the balance gas: it passes
  through at many times its bed inventory with $`n_{acc}\to0`$, so
  $`n_{ref}=n_{in}`$. It is collapsed by default and
  opens itself when either component reaches 5 %. Below 5 %, conserved;
  5–10 %, marginal — confirm the result against the loading check before using
  it; above 10 %, outside the expected envelope — save the case and report it.
  The finite-volume discretisation is conservative, so the residual reflects
  the time integration and the quadrature of the reported output only. A case saved before this release carries no
  Component 2 flux data; re-run it to fill the row.

**Computed Params.** Every dimensionless group, the feed-condition diffusivities,
Péclet numbers, minimum fluidisation velocity and Archimedes number, the
equilibrium factor $`\beta`$, equilibrium loadings, and the equilibrium
breakthrough times $`t_{bt,i}`$ — the stoichiometric
time of local-equilibrium theory, which assumes infinitely fast mass transfer
and no dispersion. Dispersion and mass-transfer resistance spread the simulated
front either side of it; $`t_{bt,i}`$ locates the front's centre of mass, not its
first appearance.

**Raw Data.** The full time series, copyable and exportable.

**Save / Load Case.** `💾 Save Case` writes a self-contained `.json` with every
input, the isotherm and mass-transfer configuration, and — if a run has
completed — the complete output time series. `📂 Load Case` restores all of it
and redraws the charts without re-solving; it first states what a case file is
and offers a template built from the setup currently on screen. Keep these in
your own folder to
build a library of validation cases; the **Case Library** tab also keeps a
quick-access copy in the browser.

**Export Report.** Produces a formatted document — operating conditions,
isotherm and mass-transfer setup, mass balance, IAST check, governing equations,
embedded chart images with an automatic reading of each figure, and full
citations — which opens in a new tab. Use the browser's Print dialog to save it
as PDF.

**Logs.** A timestamped record of the run. A hidden advanced mode shows the full
backend output for diagnosis.

## Experimental validation

Upload measured breakthrough data as `.csv`, `.xls` or `.xlsx`. The upload
button first states the expected layout and offers a **template CSV** to paste
your data into — start there rather than guessing at the headers.

Columns are matched by header name: a time column, plus any of outlet mole
fraction, outlet flow rate (SLPM), and temperature. Up to four thermocouples
named `T1`…`T4` are supported and paired in order with the four simulated axial
temperature traces.

Supply the outlet flow column as well as the mole fraction. It is not optional
decoration: the composite retention time integrates $`Q(t)y(t)`$, so without it no
$`q^{\ast}`$ is reported at all — a constant outlet flow is not a safe
assumption. The app says so at upload.

Once uploaded, the points overlay on the corresponding charts and an
**Experimental Validation** tab appears with RMSE, MAE and $`R^2`$ against your
measurements. **Clear Validation Data** removes the overlay.

### Equilibrium loading from the measured run

The same tab closes the mass balance on your uploaded trace to get
$`q^{\ast}`$ directly from the measured flows and compositions — no isotherm, no
simulation (Wilkins, Sawada & Rajendran 2022):

```math
q^{\ast}_{i,ads}=\frac{Py_{i,in}}{RT}\frac{Q_{in}}{m_{ads}}\left[\bar{t}_{comp,ads}-\bar{t}_{blank,ads}+\bar{t}_{pync}\right]
```

with the composite retention time integrated from your own effluent trace,
$`\bar{t}_{comp,ads}=\int_0^{t_\infty}\left(1-Q(t)y_i(t)/Q_{in}y_{i,in}\right)\mathrm{d}t`$,
and the desorption forms of both used automatically when the operating mode is
desorption.

Two numbers are not in the CSV and you supply them: the **blank-column retention
time** $`\bar{t}_{blank}`$, which cannot be recovered from this file and has to be
measured on a blank run, and the **skeletal density** $`\rho_{sk}`$, pre-filled as
$`\rho_s/(1-\varepsilon_p)`$ and overwritable with a helium-pycnometry value. The
pycnometric correction $`\bar{t}_{pync}=m_{ads}/(\rho_{sk}Q_{in})`$ is computed
for you.

The result is reported against **IAST evaluated on your fitted pure-component
isotherms** at the same $`P`$, $`T`$ and feed composition. Neither number depends on
the column model or the solver, so the difference between them
measures the isotherm fit and nothing else. Three conditions that bias the result are flagged
rather than left implicit: a missing flow column, a record that ends before the
effluent returns to the feed value (the integral is truncated, so $`q^{\ast}`$ is
an underestimate), and a blank time left at zero (the answer is an upper bound,
not a result).
