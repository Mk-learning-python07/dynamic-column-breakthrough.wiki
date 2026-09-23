# Adsorbent presets

| Preset | System | Isotherm | Properties from |
|---|---|---|---|
| **Zeolite 13X** (default) | CO₂/N₂ | DSL both | Haghpanah et al. (2013), Table 3; isotherm from Wilkins & Rajendran (2019) |
| **Activated Carbon** | CO₂/N₂ | Toth both | Dantas et al. (2011), Tables 1 and 8 |
| **CALF-20 (pellet)** | CO₂/N₂ | DSL (CO₂) / SSL (N₂) | Nguyen et al. (2022), Table 2 |
| **Mg-MOF-74** | CO₂/N₂ | — | Rajagopalan et al. (2016) — **isotherm parameters only** |
| **UTSA-16** | CO₂/N₂ | — | Rajagopalan et al. (2016) — **isotherm parameters only** |
| **Custom** | any | any | Everything entered by you |

For the first three presets, bed and particle properties come directly from the
cited paper. **Mg-MOF-74 and UTSA-16 ship with published isotherm parameters
only** — no published source for their $`\rho_s`$, $`C_{p,s}`$ or particle
properties has been confirmed, so selecting them leaves those fields at whatever
was last active, and the app says so in the citation box. Check the Thermal &
Transport and Column Geometry fields against your own material before relying on
a run with those two, or with Custom.
