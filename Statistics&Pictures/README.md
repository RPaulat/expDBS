# Statistics & Pictures

Plots and illustrations belonging to the manuscript *"[…] wireless implantable pulse generators for chronic deep brain stimulation in rodents"* (Frontiers in Neuroscience).

All statistical plots were produced in R with `ggstatsplot`. Each plot carries its full test statistics in the subtitle. The table below maps every file to the corresponding figure in the paper.

## Group labels used in the plot titles

The plot titles use internal group labels that do not appear in the manuscript:

| Label in plots | Meaning in the manuscript |
|---|---|
| **Group 1 (G1)** | long-term group receiving 130 Hz continuous DBS (n = 8, long-term data available for 6) |
| **Group 2 (G2)** | long-term group receiving 100 Hz theta-burst stimulation (n = 8, long-term data available for 5) |

Both groups together comprise the 16 implanted rats. The acute phase was performed in all 16 animals, so plots covering the acute phase are labelled "Group 1 & 2".

## File index

### `Statsplot_G1G2_6OHDA_acute.svg`
**Manuscript Figure 2B.** Right-forelimb paw print counts (raw contacts, cylinder test) across four time points in all 16 rats: pre-lesion baseline, day 30 after 6-OHDA, post-implantation baseline, and acute 130 Hz stimulation.

One-way repeated-measures ANOVA with Greenhouse-Geisser correction, followed by pairwise paired t-tests with Holm adjustment. Group means shown in the plot: 52.25 → 27.56 → 19.06 → 32.56.

### `Statsplot_G1_postImplant_longterm.svg`
**Manuscript Figure 2C.** Right-forelimb paw print counts in Group 1 (130 Hz continuous DBS), comparing the post-implantation baseline with the measurement after approximately four weeks of continuous stimulation. Complete-case analysis of the 6 of 8 animals with available long-term data.

Paired t-test; means 16.83 → 30.67.

### `Statsplot_cFosHisto_rats_pairedTtest.svg`
**Manuscript Figure 3C.** c-Fos-positive cell counts in the **entopeduncular nucleus (EPN)**, the rodent homologue of the internal globus pallidus. Stimulated (ipsilesional) versus non-stimulated (contralesional) hemisphere of the same animal, in rats of Group 1 after long-term 130 Hz stimulation.

Paired t-test, n = 6 pairs; means 53.83 (control) versus 111.33 (stimulated), mean difference 57.5 cells. Two animals that received only two days of long-term stimulation were excluded from this analysis.

### `SuppDrawMouseRat.svg`
Supplementary illustration of a mouse and a rat carrying head-mounted IPGs — dual-electrode setup in the mouse NAc, single-electrode setup in the rat STN. This drawing is **not** one of the numbered figures of the paper; it is provided here as additional material.

## Notes on reading the plots

**Sign of the t-statistic.** The plots report negative t-values because the difference is formed as *control minus stimulated*. The manuscript reports the magnitude. The effect direction is the one shown in the plots: stimulation increases paw print counts and c-Fos cell counts.

**p-values.** Subtitles round p to two decimals; the manuscript gives the exact values.

**Measure used in the cylinder test.** Raw paw print counts of the right (contralesional) forelimb, not a ratio or asymmetry index.
