# Isotherm models and mixture equilibrium

### Isotherm models

Eleven pure-component models, assignable independently to each component:

| Model | Notes |
|---|---|
| Linear (Henry) | $q = H P$; no saturation capacity |
| Langmuir, single-site (SSL) | |
| Dual-Site Langmuir (DSL) | |
| Toth | |
| Sips / Hill (Langmuir–Freundlich, SSLF) | |
| Freundlich | |
| Anti-Langmuir | Rising affinity with loading |
| Quadratic | |
| BET (multilayer) | |
| Type V (Langmuir + Hill step) | Stepped isotherms |
| Sips + Henry (SIPSH) | Sips with a low-pressure Henry correction |

Affinity constants accept either a pressure basis (bar) or a concentration basis
(m³/mol), and are temperature-corrected by a van 't Hoff relation. Heat of
adsorption can be a constant per component or computed from the isotherm itself.

Thirteen gases are available: H₂, N₂, O₂, Air, CO, CO₂, N₂O, H₂O, NH₃, CH₄, Ar,
Kr, He. The noble gases (He, Ar, Kr) are offered only as component 2 and are
forced to zero capacity **and** zero mass-transfer coefficient, so selecting one
cleanly reduces the run to single-component behaviour.

### Mixture equilibrium

- **IAST** (Myers & Prausnitz) by default. Works with any of the eleven models
  and is solved by a vectorised reduced-spreading-pressure iteration.
- **Extended-Langmuir competitive** mixing, available for SSL and DSL only.
  Non-iterative and faster, but it can differ noticeably from IAST for the
  weaker-adsorbing component, particularly when the two isotherm shapes differ.

IAST is bypassed automatically when either component's saturation capacity is
effectively zero.

---

**Wiki:** [Home](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki) · [The Model](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/The-Model) · [Isotherm Models](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Isotherm-Models) · [Mass Transfer](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Mass-Transfer) · [Adsorbent Presets](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Adsorbent-Presets) · [Using the App](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Using-the-App) · [Limitations](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Limitations) · [Privacy & Security](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Privacy-and-Security) · [Troubleshooting](https://github.com/Mk-learning-python07/dynamic-column-breakthrough/wiki/Troubleshooting)
