# Rest Area Commercialization Evaluation

Python source for demand estimation, activity-based simulation, system dynamics, and public finance. This repository is the home for future simulation research.

## Try the demo

From the repository root:

```sh
python -m pip install -r requirements.txt
python -m Simulation.main --config-dir examples/demo/config --input-dir examples/demo/input --output-dir runs
```

The demo runs one illustrative facility with a convenience store. It uses adapted model settings and an illustrative parking lookup. Treat the results as a demonstration of the software. The run writes its configuration and histories under `runs/demo_*`.

## Run with existing study inputs

Install the runtime dependencies with `python -m pip install -r requirements.txt`. From this checkout, point the runner to the existing files:

```sh
python -m Simulation.main \
  --config-dir "/path/to/study/Simulation/config" \
  --input-dir "/path/to/study/Simulation/input" \
  --output-dir "/path/to/new/runs"
```

| Folder | Required files |
|---|---|
| Configuration | `agent_sampling_params.json`, `activity_params.json`, `system_params.json`, `parking_avail_lookup_values.csv` |
| Input | `rest_areas.json`, `scenarios.json`, `run_plan.json` |

Use `--run-plan` to select a plan outside the input folder. Each plan contains a `runs` list. Each run identifies a site with `rest_area_id` and names its output with `run_id`. A run can also specify its scenario schedule, financial strategy, simulation length, and random seed. The runner writes the run configuration, iteration histories, and average history into a timestamped output folder.

Python callers can use `Simulation.main.run_single_simulation` with model parameters and data in memory or with the keyword arguments `config_dir` and `input_dir`.

The `spr804-snapshot` tag identifies the source copied from the local SPR-804 working folder at the time of the split. Its correspondence to every published result still needs verification.
