---
name: data-vis-bala
description: Design, choose and critique data visualisations for Bala (proteomics, spatial, bulk RNA-seq; R/ggplot2, ComplexHeatmap, Quarto). Use when asking which chart fits a result, how to show or layout a figure, how to review an existing plot, or what a chart can and cannot support. Load bala-plot-style before writing or editing plot code; it wins on titles, theme, colours, legends and other style rules.
---

# data-vis-bala

For Bala: bioinformatician working in R on proteomics, spatial and bulk RNA-seq, with reports in Quarto.
This skill decides **what to plot and how to encode it**. `bala-plot-style` decides **how the plot looks**:
load it before writing or editing any plot code, and let it override this skill on titles, subtitles,
captions, axes, ticks, colours, legends and theme.

## Core rules

1. **One figure, one message.** State the question in one sentence before choosing a chart.
   If you cannot, the chart is not ready.
2. **Look at the data first**: n, groups, missing values, zeros, range, outliers, paired or
   unpaired. Design from the actual data, never from an assumed shape.
3. **Design requests stay in chat.** When Bala asks to "design a data vis" or "design an analysis",
   show the design and code in chat (or a scratchpad file). Do not insert it into a `.qmd`,
   script or project file unless explicitly asked.
4. **Do not fabricate or hide data.** Never impute silently, fill missing values or drop outliers
   to make a nicer plot. Show missingness and uncertainty honestly.
5. **Prefer in-house tools** from Common-scripts (`MakeEnhancedVolcano`, `MakePheatmap`,
   `MakeVenn`, `MakeRidgePlot`, `EnrichDot`, `MakegProfiler`, `SummarizeNAs`) and
   `GenerateColors()` over ad hoc code. Follow their defaults; see `bala-plot-style`.
6. **Default to R** (ggplot2, ComplexHeatmap). Use Python plotting only when Bala asks; the same
   rules apply.
7. **Render and look** at the actual output before calling a figure done: clipping, overplotting,
   unreadable labels, legend overflow.

## Chart by data relationship

| What the reader must see | Default | Notes / alternatives |
|---|---|---|
| Distribution of one variable | histogram or density | n < ~30: add points or rug; label units |
| Distribution across groups | box or violin + jittered points | show n per group; never hide outliers |
| Compare a few categories | bar from zero, or lollipop | dots with CI when values are not counts or ratios |
| Rank many categories | horizontal bar or lollipop | sort by value; label values directly |
| Relationship of two continuous variables | scatter | log scale if spread spans orders of magnitude; annotate only key points |
| Many features × samples | heatmap | scale rows; state the scale; show colour key and annotations |
| Thousands of features, two groups | volcano | x = log2 fold change, y = -log10 Padj; thresholds in subtitle; `MakeEnhancedVolcano` |
| Differential abundance vs mean | MA plot | |
| Enrichment of many gene sets | dot plot | size = gene count, colour = significance; `EnrichDot` |
| Set overlap | UpSet for more than 3 sets | `MakeVenn` only for 2 to 3 sets |
| Sample structure or groups | PCA or UMAP scatter | points = samples; PCA axes carry % variance; UMAP distances not interpretable |
| Estimate with uncertainty | forest or dot with CI | reference line at 0 or 1; state what the interval is |
| Repeated observations over time | line + points | connect only ordered observations; show replicates when few |
| Many small comparisons | small multiples | shared scales across panels |

## Accuracy rules (non-negotiable)

- **Bars start at zero.** Never truncate a bar axis to exaggerate a difference.
- No 3D charts. No dual y-axes unless unavoidable; if used, label both axes unambiguously.
- No pie or donut for more than ~3 slices; composition belongs in stacked bars or dot plots.
- **Show uncertainty and n.** State what the error bar is (CI, SD, SEM). Do not draw error bars
  without defining them.
- Keep scales consistent across panels that are compared.
- Show outliers when they exist; do not clip the axis to hide them.
- Log scales: label the transformation in the axis title. Never log zero without a stated offset.
- Do not mark significance with visual gaps or star counts unless backed by the test; name the
  test and the multiple-testing correction.
- Never claim clusters in an embedding are real populations, or that distances between UMAP
  clusters are meaningful.
- Correlation in a scatter plot is not proof of causation.
- Do not use alpha or jitter so heavily that group differences disappear; summarise or facet instead.

## Encoding and legibility

- Colour must encode data, not decorate. Follow `bala-plot-style` for categorical, diverging and
  sequential palettes.
- Never rely on colour alone; add shape, line type, position or direct labels. Aim to survive
  grayscale print.
- **Sort meaningfully**: natural order for time, dose or stage; value order for ranking;
  alphabetical only for IDs.
- Direct-label series when ≤ ~4 and space allows; use a legend otherwise. Legend order must match
  visual order.
- More than ~8 categories on one colour scale is too many: facet or split.
- Avoid rotated x-axis labels; shorten, wrap or swap axes (horizontal bars).
- Aspect ratio follows the task: time series wide, scatter near square when correlation is the
  message.
- With many points, use transparency, small points, or hexbin / 2D density; avoid a solid blob.
- Axis titles name quantity and units. Title format follows `bala-plot-style` (two lines).

## Omics specifics

- **PCA**: each point is one sample's score. Label axes with PC number and % variance. Colour or
  shape by metadata (group, batch). State centre and scale choice in the subtitle. The 2D plot
  shows only the retained PCs.
- **UMAP / t-SNE**: show seed, `n_neighbors` / perplexity, and whether input was raw or PCs.
  Cluster sizes, gaps and between-cluster distances are not reliable. Do not cluster on the 2D
  coordinates.
- **Volcano**: label only selected genes (top hits or highlighted), not every point. Thresholds
  go in the subtitle. Do not hide the non-significant points or truncate axes misleadingly.
- **Heatmaps**: say whether rows are z-scored; avoid rainbow palettes; show sample annotations
  (group, batch) and n.
- **Dot plots**: dot size and colour each need their own legend with round, readable keys.
- **Intensity distributions**: log2 data; do not plot zero on a log scale; say what filtering
  removed.
- **Small groups and clinical data**: show individual points, effect sizes, CI and n; note
  confounding such as batch, purity or age.

## Workflow

1. Read the question and identify the comparison or distribution the reader needs. If ambiguous,
   state the interpretation.
2. Inspect the data in code (dimensions, NA, ranges, group counts, outliers). Never estimate from
   memory.
3. Choose the chart type and encodings; state the one takeaway message.
4. If writing code: load `bala-plot-style`, source Common-scripts, build the plot, save it
   (`ggsave` or `SaveFig`) to the project's output directory, then view the rendered image.
5. Report what the figure shows, and explicitly what it does not support.
6. Before calling it done: uncropped text; readable at print size; axes with units; n and error
   bar meaning stated; zero baseline where needed; colourblind and grayscale-safe; consistent
   scales; no misleading truncation.

## Scope

- Applies to ggplot2, ComplexHeatmap, base R, and plot designs discussed in chat.
- Does not replace `bala-plot-style` (visual style rules) or the report design rules in
  `CLAUDE.md` (Quarto / proteomicsGEA). Follow those where they apply.
- No em dashes in report or plot text.
