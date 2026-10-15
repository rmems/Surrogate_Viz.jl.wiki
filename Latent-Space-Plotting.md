# Latent Space Plotting

<details>
<summary>Relevant source files</summary>

- [plot_latent_space.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl)
- [src/kernels.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/kernels.jl)
- [src/labels.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/src/labels.jl)
- [data/math_logic_tick_telemetry.txt](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/data/math_logic_tick_telemetry.txt)
- [plot_saaq1_5_validation.jl](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_saaq1_5_validation.jl)
</details>

`plot_latent_space.jl` renders a three-panel PNG of how the SNN router's `best_walker` moves over ticks. It is the only script that uses the CUDA visual kernels (#45, #63). Other plotting scripts produce paired-run dashboards: see [SAAQ 1.5 Validation Dashboard](SAAQ-15-Validation-Dashboard), [Full Lineup Comparison](Full-Lineup-Comparison) and [Static HTML Dashboards](Static-HTML-Dashboards).

## Usage

```bash
julia plot_latent_space.jl [tick_file] [output_png] [latent_csv]
```

| Argument | Default | Notes |
|---|---|---|
| `tick_file` | `data/math_logic_tick_telemetry.txt` | Lines matching `^tick=(\d+)\s+best_walker=(\d+)`; extra fields after `best_walker` are ignored |
| `output_png` | `map_olmoe_math_logic.png` | Written with `savefig` |
| `latent_csv` | none | Optional CSV with `avg_pop_firing_rate_hz`; turns the third panel into a firing-rate overlay |

The script sets `GKSwstype=100` and `QT_QPA_PLATFORM=offscreen` (unless already set) so it runs headlessly. `main()` runs only when the file is executed directly (`abspath(PROGRAM_FILE) == @__FILE__`). The `Pkg.activate(@__DIR__)` on line 2 is **not** guarded, so `include`-ing the file still switches the active project.

If the latent CSV's row count differs from the number of tick rows, the script warns and falls back to the walker-visit overlay.

Sources: [plot_latent_space.jl#L1-L73](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl#L1-L73), [plot_latent_space.jl#L179-L201](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl#L179-L201)

## Pipeline

```mermaid
flowchart TD
    Tick["tick_telemetry text file"] --> Load["load_tick_data: tick, best_walker"]
    Latent["optional latent_telemetry.csv"] --> Fire["load_firing_weights: avg_pop_firing_rate_hz"]
    Load --> Backend{"has_cuda()?"}
    Backend -->|"yes"| CUDAB["CUDABackend()"]
    Backend -->|"no"| CPUB["CPUBackend()"]
    CUDAB --> Kern["prepare_path_raster, prepare_spike_overlay, walker_density_bins_and_counts"]
    CPUB --> Kern
    Fire --> Kern
    Kern --> P1["Panel 1: SNN Routing Path Over Time"]
    Kern --> P2["Panel 2: Best Walker Firing Density"]
    Kern --> P3["Panel 3: Spiking Overlay"]
    P1 --> PNG["3x1 PNG, 1400x1200 at 180 dpi"]
    P2 --> PNG
    P3 --> PNG
```

## Panels

| Panel | Data | Plot |
|---|---|---|
| **SNN Routing Path Over Time** | `prepare_path_raster`, 256 tick bins × 128 walker bins, `max_walker = 2047` | `:hot` heatmap with the raw `(tick, best_walker)` points scattered on top |
| **Best Walker Firing Density** | `walker_density_bins_and_counts`, 32 bins over 0–2047 | Bar chart |
| **Spiking Overlay** | `prepare_spike_overlay`, same grid. Its title says "(walker visits)" without a latent CSV and "(population firing)" with one. | `:inferno` heatmap of the per-bin mean |

Titles get a " (CUDA)" suffix when the CUDA backend was chosen. Axis labels come from `pretty_column` in the [Label Registry](Label-Registry), for example "Tick" and "Best Walker Index". The heatmaps use `yflip=true` with `ylims=(0, 2047)`, so high walker indices are at the top. A code comment explains that GR cannot take `ylims=(2047, 0)`.

Non-finite firing values become `NaN` before binning and are dropped from the overlay mean. Empty bins stay `0.0`, so the PNG has no `NaN` holes. See [CUDA Acceleration](CUDA-Acceleration#path-raster-and-spike-overlay-63).

Sources: [plot_latent_space.jl#L83-L177](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/plot_latent_space.jl#L83-L177)

## Sample data

`data/math_logic_tick_telemetry.txt` is tracked and holds 10,000 tick rows. The test `first OLMoE math_logic tick raster — no NaN in grids` loads it, and so does the `cuda-visuals` CI script (`xvfb-run -a julia plot_latent_space.jl data/math_logic_tick_telemetry.txt /tmp/ci_map.png`). `data/english_snn_tick_telemetry.txt` is also tracked.

Sources: [test/runtests.jl#L863-L880](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/test/runtests.jl#L863-L880), [.github/scripts/run_cuda_visuals.sh](https://github.com/rmems/Surrogate_Viz.jl/blob/512817521912c83de8bb2daeddae34ad5c0f05bc/.github/scripts/run_cuda_visuals.sh)

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
