# MultilayerRobustness

Julia implementation accompanying **Improving the Resistance-Based Robustness of Multilayer Networks Through Inter-Layer Link Placement**. The code selects inter-layer links under a fixed budget and evaluates resistance on the augmented supra-graph.

## Install and run

The supplied Manifest was generated with Julia 1.12.6. From the repository root:

```sh
julia --project=. -e 'using Pkg; Pkg.instantiate()'
julia --project=. main.jl --help
julia --project=. main.jl /path/to/nodes.txt /path/to/layers.txt /path/to/edges.txt
```

Provide your own input files. With no command-line arguments the loader reads `nodes.txt`, `layers.txt`, and `edges.txt` from `data/` or the directory in `MULTILAYER_DATA_DIR`. The node and layer files contain an integer ID followed by an optional label. In the edge file use four columns for an intra-layer link (`layer u v weight`) or five for an explicitly layered link (`layer_u u layer_v v weight`). Whitespace, tabs, and commas are accepted. Empty lines and lines starting with `#` are skipped.

## Experiment settings

Edit `config.jl` to set the edge budget, screening size, solver tolerance, attack fractions, and random seed for the main experiment. The supplied configuration uses a budget of 100 and uniform conductances of 1 within layers and 10 between layers. Inspect thresholds and evaluation settings before comparing a run with a particular paper figure. Outputs are written under `results/`. The repository contains source code only; input datasets and historical results are excluded.

## Code map

| Entry | Purpose |
| --- | --- |
| main.jl, MultilayerRobustness.jl | Full experiment and module assembly |
| graph_data.jl, read_graph.jl, candidates.jl | Supra-graph construction and candidate links |
| screening.jl, schur.jl, greedy.jl | Terminal screening, Schur reduction, greedy updates |
| algorithm5_spectral.jl, dynamic_coordinates.jl, convex_hull_core/ | Spectral representatives and coordinate updates |
| baselines.jl, evaluation.jl, attacks.jl | Comparison algorithms, scoring, and failure experiments |
| RunAlgorithm5_Only.jl, RunZhou_Only.jl | Standalone experiments with their own parameter blocks |
| RunRandom20_Only_annotated.jl | Repeat random placements using an earlier output directory supplied through MULTILAYER_RUN_DIR |

In this source version, Algorithm 5 forms the union of layer and global hull representatives and considers admissible missing inter-layer links with both endpoints in that union (see algorithm5_spectral.jl).

## Verification

Run each script in a separate Julia process. The following checks construct small graphs in memory and use temporary output directories.

```sh
julia --project=. verify_revision.jl
julia --project=. verify_deter.jl
```
