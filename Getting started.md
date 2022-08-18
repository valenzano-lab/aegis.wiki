## How to install

### Install from PyPI

You can install the latest version of AEGIS from [PyPI](https://pypi.org/project/aegis-sim/). We recommend that you install it into a [virtual environment](https://docs.python.org/3/library/venv.html).
You can install it by running the following command in your terminal:

```bash
pip install aegis-sim
```

Ensure that you have Python 3.6+ installed. You can check your Python version by running `python3 --version`. Also, it is advisable that your 'pip' is up to date (`pip install --upgrade pip`).

To check if the installation is successful, run `aegis -h`. If it is, the output will contain `Aging of Evolving Genomes In Silico`; if not, it will say `aegis: command not found`.

### Install from a GitHub repo

Use this method of installation if you are a developer. Running the `install_dev` script build the package and install it in the editable mode in a new virtual environment as well as run all the tests.

```bash
# Unix/macOS
git clone git@github.com:valenzano-lab/aegis.git
cd aegis
make install_dev
```

## How to use

To use AEGIS, you must perform two steps: configure the simulation parameters and start the simulation.

### 1. Configuring the simulation parameters

Before running a custom AEGIS simulation, you must create a configuration file in [YAML](https://en.wikipedia.org/wiki/YAML)
format. This file will contain your custom parameter values. You can prepare it in any text editor.

List of parameters and all relevant details can be found in the [[Reference]]. Default parameter values are set in the file [default.yml](https://github.com/valenzano-lab/aegis/blob/v2/src/aegis/parameters/default.yml).

An example of a valid YAML file named `config.yml`:

```yml
RANDOM_SEED_: 42
STAGES_PER_SIMULATION_: 10000
MAX_LIFESPAN: 50
```

### 2. Starting the simulation

Start a simulation by running a single command in your terminal:

```sh
aegis {path/to/file}.yml # In this case config.yml
```

As the simulation runs, you will be notified about the progress. The simulation is finished when you receive the message _Simulation is successfully finished_. You can then inspect the [[output files|Reference]].

<!-- 1. **Create a configuration file**

   Before running a custom AEGIS simulation, you must create a configuration file (in [YAML](https://en.wikipedia.org/wiki/YAML) format) which will contain your custom parameter values.
   List of modifiable parameters, and all relevant details can be found in the [wiki](https://github.com/valenzano-lab/aegis/wiki/Input).
   Default parameter values are set in the file [default.yml](src/aegis/parameters/default.yml).

   An example of a YAML file:

   ```yml
   # custom.yml

   RANDOM_SEED_: 42
   STAGES_PER_SIMULATION_: 10000
   MAX_LIFESPAN: 50
   ```

1. **Start the simulation**

   ```sh
   $ aegis {path/to/file}.yml # In this case, `aegis custom.yml`
   ```

1. **Inspect the output**

   Output files will be created in the `{path/to/file}` directory (in this case, in the `custom` directory) which will have the following structure:

   ```bash
   {path/to/file}/
       progress.log
       {ecosystem-number}/
           output-summary.json
           snapshots/
               demography/
                   {stage}.feather
                   ...
               genotypes/
                   {stage}.feather
                   ...
               phenotypes/
                   {stage}.feather
           visor/
               genotypes.csv
               phenotypes.csv
               spectra/
                   age_at_birth.csv
                   age_at_end_of_sim.csv
                   age_at_genetic.csv
                   age_at_overshoot.csv
                   age_at_season_shift.csv
                   cumulative_ages.csv
   ```

   Detailed description of the content and format of output files can be found in the [wiki](https://github.com/valenzano-lab/aegis/wiki/Output). -->
