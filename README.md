# Rest Area Commercialization Evaluation

A standalone Python simulation framework for evaluating the commercial potential of highway rest areas. It models how passenger and truck traffic translates into stops, parking demand, traveler activities, consumer spending, and daily public cash flow.

## Try the demo

From the repository root:

```sh
python -m pip install -r requirements.txt
python -m Simulation.main --config-dir examples/demo/config --input-dir examples/demo/input --output-dir runs
```

The demo runs one illustrative facility with a convenience store. It uses adapted model settings and an illustrative parking lookup. Treat the results as a demonstration of the software. The run writes its configuration and histories under `runs/demo_*`.

## Run with your own inputs

Install the runtime dependencies with `python -m pip install -r requirements.txt`. From this checkout, point the runner to the existing files:

```sh
python -m Simulation.main \
  --config-dir "/path/to/config" \
  --input-dir "/path/to/input" \
  --output-dir "/path/to/new/runs"
```

| Folder | Required files |
|---|---|
| Configuration | `agent_sampling_params.json`, `activity_params.json`, `system_params.json`, `parking_avail_lookup_values.csv` |
| Input | `rest_areas.json`, `scenarios.json`, `run_plan.json` |

Use `--run-plan` to select a plan outside the input folder. Each plan contains a `runs` list. Each run identifies a site with `rest_area_id` and names its output with `run_id`. A run can also specify its scenario schedule, financial strategy, simulation length, and random seed. The runner writes the run configuration, iteration histories, and average history into a timestamped output folder.

Python callers can use `Simulation.main.run_single_simulation` with model parameters and data in memory or with the keyword arguments `config_dir` and `input_dir`.


## Model architecture

[![Conceptual diagram of rest area demand, traveler behavior, parking feedback, and public finance](docs/model-architecture.png)](docs/model-architecture.png)

The diagram shows the conceptual model. The table maps its main components to the current implementation.

| Component | What the simulation does |
|---|---|
| Scenario management | Applies scheduled changes to site conditions, services, parking capacity, and demand assumptions. |
| Capture rate and demand | Estimates stopping demand from baseline capture and changes in perceived parking availability, nearby travel centers, and truck parking information. Commercial scenarios can add trips tied to specified activities. |
| Arrival times and unmet demand | Samples vehicle entry times and uses past unmet demand to adjust later arrivals. |
| Traveler behavior and facility use | Generates passenger and truck populations, assigns traveler characteristics, plans activities and spending, simulates parking and realized activities, and estimates facility utilization. |
| Public finance and system dynamics | Aggregates realized spending, computes daily public revenue and costs, and updates the public budget. Parking and unmet-demand states also carry forward between days. |

The diagram includes several conceptual details that differ from the current runner. Distance to the closest major city does not enter the runtime capture-rate calculation. The mainline truck share shown in the diagram is distinct from the passenger/truck split used for captured demand, which is set through `passenger_vehicle_ratio`. Commercial demand is represented as scenario-induced trips tied to activities, so the runner does not require a separate demand model for each service. The active finance path reports spending and public revenue. A separate service-provider revenue helper exists in the source but is not called by the standard runner.

## Source layout and outputs

| Path | Contents |
|---|---|
| `Simulation/main.py` | Command-line runner and Python entry point for individual runs |
| `Simulation/demand/` | Capture rate, demand generation, and arrival-time adjustment |
| `Simulation/abm/` | Traveler generation, activity planning, parking, and service utilization |
| `Simulation/sd/` | Stock and flow logic |
| `Simulation/simulation/` | Scenario management, daily simulation engine, and public finance |
| `examples/demo/` | Complete input set for a small illustrative run |

The output history can include demand, parking, activity, spending, and public finance results. Use `output_options` in the run plan to control which detailed records are retained. A fixed `random_seed` supports repeatable comparisons with the same inputs and environment.

The runner executes simulations in daily time steps. Annual cash-flow projections, discounted net present value calculations, and large distributed scenario sweeps can be built on top of the outputs using separate analysis workflows.
