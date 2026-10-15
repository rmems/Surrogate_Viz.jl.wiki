# Label Registry

Centralized human-readable label registry for Surrogate_Viz — **source:** `src/labels.jl`.
All plot axes, legends, condition names, and model names reference this module
(`Surrogate_Viz.jl` re-exports it). Landed in #56; test coverage in `test/runtests.jl` (#49).

## Why it exists

The same eight model slugs were previously retyped in three files
(`compare_full_lineup_saaq1_5.jl`'s `MODEL_ORDER`, `plot_saaq1_5_validation.jl`'s
`MODELS`, and `MODEL_DISPLAY`'s key set), so a rename needed three synchronized
hand-edits with nothing tying them together — and the repo had already been
through exactly that rename once (GH#40). The registry is now the single place
the roster is declared.

## The roster: `KNOWN_MODEL_SLUGS`

Canonical presentation order (a `Dict` is unordered, so `MODEL_DISPLAY` alone
cannot serve as the roster):

| # | Slug | Display name (`pretty_model`) |
|---|------|-------------------------------|
| 1 | `olmoe_1b_7b_f16` | OLMoE 1B-7B |
| 2 | `qwen3_moe_iq3_m` | Qwen3 MoE |
| 3 | `gemma4_26b_a4b_iq4_nl` | Gemma4 26B-A4B |
| 4 | `deepseek_coder_v2_lite_q6_k_l` | DeepSeek Coder V2 Lite |
| 5 | `llama_3_2_dark_champion_q5_k_m` | Llama 3.2 Dark Champion |
| 6 | `zaya1_8b_q8_0` | Zaya 1.8B |
| 7 | `kimi_vl_a3b_q6_k` | Kimi VL A3B |
| 8 | `marco_nano_base_q8_0` | Marco Nano Base |

`known_model_slugs_consistent()` asserts `KNOWN_MODEL_SLUGS` and the keys of
`MODEL_DISPLAY` describe the same set — adding to one without the other is a
test failure, not a silent drift.

## Label dictionaries

| Registry | Purpose | Examples |
|----------|---------|----------|
| `CONDITION_LABELS` | Condition codes → display | `sviz_math_logic` → "Math & Logic"; `baseline` → "Baseline (Control Off)"; `treatment` → "Treatment (Control On)" |
| `COLUMN_LABELS` | Column/axis names → display | `avg_pop_firing_rate_hz` → "Population Firing Rate (Hz)"; `saaq_delta_q_v15_target` → "SAAQ Delta Q (v1.5 Target)" |
| `MODEL_DISPLAY` | Model slug → display name | see table above |

Accessors: `pretty_model(slug)`, `pretty_condition(code)`, `pretty_column(name)`
— all fall back to the input unchanged when unlisted.

## Walker behavioral groups

`classify_walkers(tick_data; attractor_threshold=0.05, rare_threshold=0.001)`
buckets `best_walker` indices into `WalkerGroup(id, role, label)` with roles
`:attractor` (freq ≥ 0.05), `:explorer` (≥ 0.001), `:rare` — labels like
"Attractor #129", "Explorer #1527", "Rare #42".

## Related

- [MoE Target Models](MoE-Target-Models)
- [Full Lineup Comparison](Full-Lineup-Comparison)
- [SAAQ 1.5 Validation Dashboard](SAAQ-15-Validation-Dashboard)
- [Test Suite Overview](Test-Suite-Overview)


---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), checked against the code*
*Sources: package tip `5128175` (main; julia = "1.12")*
