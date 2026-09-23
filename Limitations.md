# Limitations

Read these before quoting a number from this tool.

- **Dry basis only.** Water vapour and humidity co-adsorption are not modelled;
  the feed is always treated as dry. Planned for a future version.
- **Two components.** Not three, and no inert carrier beyond the second
  component.
- **Single column, single step.** One adsorption or one desorption step. There
  is no cycle scheduling, no pressure equalisation, and no multi-column PSA/TSA
  sequence.
- **Radially lumped.** One dimension along the bed, plus a wall energy balance.
  No radial profile.
- **Correlations have fitted ranges.** Small particles at high flow in
  particular can take the film, dispersion and heat-transfer correlations
  outside the range they were fitted in. Check Computed Params, including the
  minimum fluidisation velocity, before using such a run.
- **No macOS build yet.** Windows and Linux only. A macOS build is planned for
  a future release. Running from source is not an option in the meantime: the
  engine source is not published.
- **The LDF lumping has a stated range of validity.** The single linear-driving-
  force coefficient, and the linear addition of film, macropore and micropore
  resistances that produces it, hold for $`1>\beta>0.5`$ and degrade below that
  (Ruthven Ch. 8), where $`\beta=1-q^{\ast}/q_s`$ is reported on the Computed
  Params tab. Several of the bundled presets sit below 0.5 — Zeolite 13X is at
  0.34. This does not invalidate a fitted $`k`$, which absorbs it; what it means
  is that at low $`\beta`$ the breakthrough *time* and capacity are reliable while
  the front *width* is the uncertain part, since a self-sharpening front is
  represented too broadly by a linear driving force.
- **No worked examples ship with the application.** Presets set isotherm
  parameters and, for three of the five, bed properties; a complete validated
  scenario is not included.
- **Educational and exploratory use.** Outputs should be validated against your
  own data and reviewed with engineering judgement before informing any design
  or decision. The author accepts no liability for results applied beyond that.
