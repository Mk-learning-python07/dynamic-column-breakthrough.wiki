# Mass transfer

### Mass transfer

Linear driving force throughout, with the overall coefficient built from
resistances in series (Glueckauf approximation):

$$\frac{1}{K}=\underbrace{\frac{R_p}{3k_f}\frac{q^{*}}{c}}_{\text{film}}+\underbrace{\frac{R_p^2}{15\varepsilon_p D_p}\frac{q^{*}}{c}}_{\text{macropore}}+\underbrace{\frac{r_c^2}{15D_c}}_{\text{micropore}}$$

Five modes are selectable:

| Mode | What it uses |
|---|---|
| **Macropore** | Macropore diffusion alone, optionally with Knudsen via the Bosanquet equation |
| **Film** | External film alone, $k_f$ from Wakao & Funazkri (1979) |
| **Micropore** | Intracrystalline diffusion alone, $D_c$ entered per component |
| **Combined** | Any mix of film / macropore(+Knudsen) / micropore, ticked individually |
| **Constant k** | An already-fitted LDF constant entered directly, bypassing every diffusivity estimate |

Molecular diffusivity is estimated by the Fuller correlation from the two gases
selected, and previewed live in the sidebar. A **Reality Check** panel compares
your $h_{in}$, $h_{out}$ and $k_z$ against three published correlations (Leva &
Grummer 1948; Yagi & Kunii 1957; a Sieder–Tate-style external correlation) so
fitted heat-transfer coefficients can be sanity-checked.

---

**Wiki:** [Home](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki) · [The Model](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/The-Model) · [Isotherm Models](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Isotherm-Models) · [Mass Transfer](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Mass-Transfer) · [Adsorbent Presets](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Adsorbent-Presets) · [Using the App](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Using-the-App) · [Limitations](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Limitations) · [Privacy & Security](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Privacy-and-Security) · [Troubleshooting](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Troubleshooting)
