# SomatoSim Engine

An object-oriented Python simulation of cold-temperature signaling through a simplified spinothalamic pathway.

![SomatoSim demonstration](examples/somatosim_trace.png)

## Overview

SomatoSim Engine translates biological sensory signaling into a structured software system.

The simulation models how cold temperatures influence TRPM8-inspired receptor activation. That activation is converted into fluctuating neural firing rates and transmitted toward a simulated somatosensory cortex.

## Simulated pathway

1. Temperature input
2. TRPM8-inspired channel activation
3. Peripheral thermoreceptor response
4. Dorsal horn relay
5. Spinothalamic tract
6. Thalamic relay
7. Somatosensory cortex

Each stage receives a neural signal object and produces a new output.

## Engineering features

* Object-oriented architecture
* Stateful receptor responses
* Logistic activation modeling
* Seeded biological noise
* Configurable neural relays
* Command-line interface
* CSV data export
* Automated unit testing
* Optional data visualization

## Technology

* Python
* Object-oriented programming
* Dataclasses and type hints
* `math`, `random`, and `time`
* `unittest`
* Matplotlib for optional visualization

## Run the simulation

SomatoSim requires Python 3.10 or newer.

Install the project:

```bash
python -m pip install -e .
```

Run the default simulation:

```bash
python -m somatosim
```

Run a customized simulation:

```bash
python -m somatosim --temperatures 35,30,25,20,15,10 --samples 6 --seed 123
```

## Run the tests

```bash
python -m unittest discover -s tests -v
```

The project currently contains 11 automated tests.

## Scientific scope

SomatoSim is an educational firing-rate simulation.

It does not model individual action potentials, membrane currents, spatial anatomy, or complete TRPM8 biophysics. Relay gains, noise, and latencies are illustrative parameters.

It is not intended for diagnosis, patient monitoring, or clinical decision-making.

## Author

Levar Moore
M.S. Clinical Neuroscience

## License

Released under the MIT License.
