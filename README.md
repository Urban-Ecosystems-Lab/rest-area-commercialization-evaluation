# Rest Area Commercialization Evaluation

This repository provides a reusable agent- and activity-based framework for evaluating commercial performance at highway rest areas. It was developed as part of ADOT research project SPR 804, *Potential Revenue Generation Through the Commercialization of Arizona Rest Areas*. The companion **SPR 804 Arizona Rest Areas Commercialization Evaluation** repository contains the Arizona study workflows and other project tasks, including benchmarking, site analysis, calibration, and scenario experiments.

<!-- Add the public GitHub URL for SPR 804 Arizona Rest Areas Commercialization Evaluation when available. -->

## How the model works

1. **Estimate stopping demand.** The capture-rate module starts with mainline traffic and a baseline share of vehicles that stop. It adjusts capture based on factors such as perceived parking availability, nearby travel centers, and truck parking information. The demand module splits captured vehicles into passenger vehicles and trucks and can add trips associated with specific commercial services.
2. **Generate travelers and arrivals.** The model samples vehicle arrival times and accounts for the effects of previously unmet demand. It generates passenger and trucker populations and assigns characteristics used in the behavior simulation.
3. **Plan activities and simulate the stop.** Travelers receive activities, durations, and spending based on their needs and available services. The model simulates arrivals, parking, and departures to determine which planned activities are realized. It tracks parking and facility utilization by site and facility.
4. **Track spending, public finance, and feedback.** The model aggregates realized consumer spending, estimates daily public revenue and costs, and updates the public budget. Parking and unmet-demand conditions can influence subsequent days. Scheduled scenarios can change commercial services, parking capacity, and other site conditions.

The figure below shows the conceptual model used in the Arizona study.

[![Overview of rest area demand, traveler behavior, parking feedback, and public finance](docs/model-architecture.png)](docs/model-architecture.png)

## Parking feedback and behavioral equilibrium

The framework accounts for how travelers respond to parking conditions. Demand that goes unmet on one visit can change when or whether travelers stop on a later trip. Travelers first arrive with a plan for their stop. A truck driver might plan to park for a meal and a rest, while a passenger might plan a short restroom stop. The model checks whether suitable parking is available when each vehicle arrives. When travelers cannot find parking that meets their needs, some or all of their planned activities may go unfulfilled. These missed stops contribute to a dissatisfaction memory. As it builds, some travelers who would have arrived during a busy period shift their arrival to a less crowded time. Others skip the rest area entirely. This feedback represents how expectations can change through prior experience or information shared among travelers.

The simulation uses repeated warm-up iterations to let these travel patterns reach an equilibrium. As travelers adjust when and whether they stop, the share unable to find suitable parking can stabilize. The model treats stable losses and a sufficiently low truck loss rate as signs of behavioral equilibrium. Analysis begins once those conditions are met or the warm-up limit is reached. Both the warm-up limit and the analysis length are configurable.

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

## Repository Structure

```text
rest-area-commercialization-evaluation/
├── docs/
│   └── model-architecture.png
├── examples/
│   └── demo/
│       ├── config/
│       │   ├── activity_params.json
│       │   ├── agent_sampling_params.json
│       │   ├── parking_avail_lookup_values.csv
│       │   └── system_params.json
│       └── input/
│           ├── rest_areas.json
│           ├── run_plan.json
│           └── scenarios.json
├── Simulation/
│   ├── abm/
│   │   ├── __init__.py
│   │   ├── abm_model.py
│   │   ├── activity_assignment.py
│   │   ├── activity_load_simulator.py
│   │   ├── characteristic_assignment.py
│   │   ├── facility_traffic_simulator.py
│   │   ├── population_generation.py
│   │   └── sampling.py
│   ├── demand/
│   │   ├── __init__.py
│   │   ├── capture_rate.py
│   │   ├── demand_generation.py
│   │   ├── entry_time_and_unsatisfied_demand.py
│   │   ├── entry_time_sampler.py
│   │   └── serviceQ_model.py
│   ├── sd/
│   │   ├── __init__.py
│   │   ├── flow.py
│   │   ├── flow_functions.py
│   │   ├── sd_model.py
│   │   └── stock.py
│   ├── simulation/
│   │   ├── __init__.py
│   │   ├── engine.py
│   │   ├── public_finance_model.py
│   │   ├── revenue_capture.py
│   │   └── scenario_manager.py
│   └── main.py
├── README.md
└── requirements.txt
```

### Main modules

- [`Simulation/main.py`](Simulation/main.py) runs individual simulations and batches from a run plan.
- [`Simulation/demand/`](Simulation/demand/) estimates stopping demand and models vehicle arrivals and unmet demand.
- [`Simulation/abm/`](Simulation/abm/) generates travelers and simulates activity planning, parking, and facility use.
- [`Simulation/sd/`](Simulation/sd/) defines the stock and flow logic.
- [`Simulation/simulation/`](Simulation/simulation/) coordinates scenarios, daily simulation, and public finance.

## Adapting the model for other studies

The framework and its capture-rate model were developed for Arizona rest areas. The framework can be used in other locations with different baseline stopping rates, coefficients that describe how stopping responds to local conditions, or a different capture-rate formulation. The current formulation is in [`Simulation/demand/capture_rate.py`](Simulation/demand/capture_rate.py).

The activity model can also incorporate additional activities and commercial amenities. New traveler characteristics can be represented alongside rules for how those characteristics affect the activities travelers choose, how long they stay, and what they spend.


## Contact

For questions or feedback regarding the simulation framework, contact [shamshiripour@arizona.edu](mailto:shamshiripour@arizona.edu) or [danialchekani@arizona.edu](mailto:danialchekani@arizona.edu).

## Acknowledgements

This framework was funded by and developed for Arizona Department of Transportation research project SPR 804, *Potential Revenue Generation Through the Commercialization of Arizona Rest Areas*.
