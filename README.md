# Rest Area Commercialization Evaluation

This repository provides a reusable agent- and activity-based framework for evaluating commercial performance at highway rest areas. It was developed as part of ADOT research project SPR 804, *Potential Revenue Generation Through the Commercialization of Arizona Rest Areas*. The [companion project repository](../spr-804-arizona-rest-areas-commercialization-evaluation/) contains the Arizona study workflows and other project tasks, including benchmarking, site analysis, calibration, and scenario experiments.

## How the model works

1. **Estimate stopping demand.** The capture-rate module starts with mainline traffic and a baseline share of vehicles that stop. It adjusts capture based on factors such as perceived parking availability, nearby travel centers, and truck parking information. The demand module splits captured vehicles into passenger vehicles and trucks and can add trips associated with specific commercial services.
2. **Generate travelers and arrivals.** The model samples vehicle arrival times and accounts for the effects of previously unmet demand. It generates passenger and trucker populations and assigns characteristics used in the behavior simulation.
3. **Plan activities and simulate the stop.** Travelers receive activities, durations, and spending based on their needs and available services. The model simulates arrivals, parking, and departures to determine which planned activities are realized. It tracks parking and facility utilization by site and facility.
4. **Track spending, public finance, and feedback.** The model aggregates realized consumer spending, estimates daily public revenue and costs, and updates the public budget. Parking and unmet-demand conditions can influence subsequent days. Scheduled scenarios can change commercial services, parking capacity, and other site conditions.

The figure below shows the conceptual model used in the Arizona study. The capture-rate model used here was developed for Arizona rest areas. For a new setting, researchers can recalibrate it using local data or implement their own capture-rate model in [`Simulation/demand/capture_rate.py`](Simulation/demand/capture_rate.py) and wire it into the runner. The figure includes some study concepts, such as distance to the nearest major city, that the current runner does not use directly. The runner reports consumer spending and public revenue.

[![Overview of rest area demand, traveler behavior, parking feedback, and public finance](docs/model-architecture.png)](docs/model-architecture.png)

## Try the demo

From the repository root, install the dependencies and run the included example:

```sh
python -m pip install -r requirements.txt
python -m Simulation.main --config-dir examples/demo/config --input-dir examples/demo/input --output-dir runs
```

The demo simulates one illustrative facility with a convenience store. Its settings and parking lookup are intended for demonstrating the workflow. The runner writes the configuration and histories under `runs/demo_*`.

## Input files

Use the [demo inputs](examples/demo/) as working examples for the file formats. The runner expects JSON objects and a CSV with a header row.

| Folder | File | Expected format and contents |
|---|---|---|
| Config | [`agent_sampling_params.json`](examples/demo/config/agent_sampling_params.json) | JSON object with `modal_split`, `age_gender`, and `trucker_behavior` settings for sampling travelers and vehicle occupancy. |
| Config | [`activity_params.json`](examples/demo/config/activity_params.json) | JSON object keyed by `passenger` and `truck`, with activity and sampling settings for each traveler type. |
| Config | [`system_params.json`](examples/demo/config/system_params.json) | JSON object grouping capture-rate coefficients, parking feedback, unmet-demand memory, warm-up and convergence settings, fuel assumptions, and operating costs. |
| Config | [`parking_avail_lookup_values.csv`](examples/demo/config/parking_avail_lookup_values.csv) | Numeric lookup table with the columns `Car_Parking_Spaces_Avail`, `truck_space_avail_over_0`, and `Perceived_Parking_Avail_hat`. |
| Input | [`rest_areas.json`](examples/demo/input/rest_areas.json) | JSON object keyed by rest area ID. Each site contains a `facilities` object keyed by facility ID. Facility records describe traffic, baseline capture, vehicle mix, parking supply, services, and arrival-time distributions. |
| Input | [`scenarios.json`](examples/demo/input/scenarios.json) | JSON object keyed by scenario ID. Entries specify the site or facility scope and the effects to apply. |
| Input | [`run_plan.json`](examples/demo/input/run_plan.json) | JSON object with a `runs` array. Each run names a `run_id` and a `rest_area_id`. It can also specify simulation days, seed, iterations, scheduled scenarios, financial assumptions, and output options. Scheduled scenarios reference IDs from `scenarios.json` and, where applicable, facility IDs from the selected site. |

## Run your own cases

Point the runner at the folders holding your configuration and input files:

```sh
python -m Simulation.main \
  --config-dir "/path/to/config" \
  --input-dir "/path/to/input" \
  --output-dir "/path/to/runs"
```

Use `--run-plan` to load a run plan from another location. The runner writes the run configuration, per-iteration histories, and averaged history to a timestamped folder. Use `output_options` to select detailed records and `random_seed` to generate repeatable runs with the same settings and environment.

Python callers can import `run_single_simulation` from `Simulation.main` and supply inputs in memory or point to folders with `config_dir` and `input_dir`. The core runs in daily time steps. Annual cash-flow projections, net present value, and large scenario sweeps use separate experiment workflows.

## Source layout

| Path | Contents |
|---|---|
| [`Simulation/main.py`](Simulation/main.py) | Command-line runner and Python entry point |
| [`Simulation/demand/`](Simulation/demand/) | Capture rate, demand, and arrival-time adjustment |
| [`Simulation/abm/`](Simulation/abm/) | Traveler generation, activity planning, parking, and facility utilization |
| [`Simulation/sd/`](Simulation/sd/) | Stock and flow logic |
| [`Simulation/simulation/`](Simulation/simulation/) | Simulation engine, scenario management, and public finance |
