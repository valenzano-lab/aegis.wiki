This page gives a categorized list of customizable parameters in AEGIS along with their allowed values and technical descriptions.
Default parameter values can be found [here](https://github.com/valenzano-lab/aegis/blob/v2/src/aegis/parameters/default.yml).

The allowed values belong to one of the following categories:

- `none` which means no input (e.g. `RANDOM_SEED_: `)
- `bool`, a Boolean value (e.g. `G_surv_evolvable: true`)
- `int`, `int(0+)`, `int(1+)`, `int (0, 3+)` an integer value with no limit, zero and above, one and above, or three and above including zero
- `float`, a float value
- `str`, a string value
- `[]`, `[str, int, str]`, an empty list or a list with values

## General

### STAGES_PER_SIMULATION\_

- int (1+)
- The number of stages that the simulation will run for.
- Note that the stage is unitless – it does not represent one year/month/day. It does not have a fixed interpretation, instead it should serve as a relative measure for other life history traits. For example, reaching maturity at age 10 means that one reproductive cycle takes one tenth of the maturation period.

### RANDOM_SEED\_

- none or int
- Seed for the random number generator.
- If a seed is given, then the simulation will yield the same results every time it is run (given that other parameters are held constant); otherwise, it will yield different results every time. If you want the output of the simulation to be reproducible, set the seet.

## Data recording

Every stage the population evolves a bit. However, evolution is slow and data is large, so to preserve computational speed and storage space, the evolving data is not recorded every stage; instead, it is recorded at larger intervals. The parameters listed below allow the specification of the length of the intervals at which different data is being recorded.

### LOGGING_RATE\_

- int (0+)
- Number of stages that pass between each output to the terminal.
- The terminal output specifies the current stage and the final stage.

### PICKLE_RATE\_

- int (0+)
- Number of stages that pass between recording the pickle files.
- Pickles are files that contains all data about a population at a certain stage. They are useful for data analyses that require individual-specific data (and not population-aggregated data). Also the population they record can be used as the initial population of future simulations.

### SNAPSHOT_RATE\_

- int (0+)
- Number of stages that pass between recording snapshot data.
- Snapshot files contain individual-specific genomic, phenotypic and life history data. These are useful for analyses that require more granularity than population-aggregated data.

### VISOR_RATE\_

- int (0+)
- Number of stages that pass between recording visor data.
- Visor files contain population-aggregated genomic, phenotypic and life history data. These are useful for general data analyses and visualization.

### POPGENSTATS_RATE\_

- int (0+)
- Number of stages that pass between calculating and recording population genetic metrics.

### POPGENSTATS_SAMPLE_SIZE\_

- int (0, 3+)
- Number of individuals whose data is used to calculate population genetic metrics.

## Overcrowding

When the population size exceeds a certain threshold, negative density-dependent effects afflict the population – individuals are subjected to additional source of mortality. When the population size drops below the threshold, the effect is immediately alleviated.

### MAX_POPULATION_SIZE

- int (1+)
- Maximum population size that does not experience negative density effects.

### OVERSHOOT_EVENT

- starvation, cliff, treadmill_random, treadmill_zoomer, treadmill_boomer
- The distribution of the negative density effects across time and individuals.
- **Distribution across individuals**. For `starvation`, `cliff` and `treadmill_random` the probability to die is equal for all individuals. For `treadmill_zoomer`, the individuals are sorted by age and then a specific number of individuals is removed starting from the youngest. For `treadmill_boomer` it is the opposite, dying starts from the oldest.
- **Distribution across time**. For all schemes except `starvation`, the population size correction is immediate. This means that the population size is brought under the maximum cap in one stage. In `starvation`, however, the number of killed individuals starts at 5% and then increases each subsequent stage of overcrowding. The exact proportion of the surviving population equals $0.95^t$ where $t$ is the number of uninterrupted stages of overcrowding.
- In all `treadmill` schemes, there is no overcorrection; after an overcrowding event, the population is brought exactly down to its potential maximum size. However, in `starvation` and `cliff`, overcorrections do occur. In `starvation` it is because the proportion of killed individuals is not tied to population size but to starvation time. When overcrowding happens with `cliff` setup, the population is brought down to a certain fraction of the maximum population size (`CLIFF_SURVIVORSHIP`).

### CLIFF_SURVIVORSHIP

- none or float (0-1)
- Fraction of the population that survives a cliff event.
- If it were 1, the effect would be equal to `tradmill_random`.

### STAGES_PER_SEASON

- int (0+)
- Duration of a season.
- If this number is set to 0, there are no seasons which means that the population is non-annual and the generations are overlapping. All offspring are directly added to the population and overcrowding can occur. If this number is set to 1+, the population is annual and the generations are non-overlapping. No offspring are added directly to the population; instead they are kept aside. At the end of the season, all living individuals are killed and all offspring are brought to life. This means that all individuals are of the same age and that no overcrowding can occur (since offspring do not get counted in the census).

## Reproduction

### MATURATION_AGE

- int (1+)
- Age below which the individual cannot reproduce.

### REPRODUCTION_MODE

- sexual, asexual, asexual_diploid
- Mode of reproduction.
- For `sexual` and `asexual_diploid` schemes, the individuals are diploid, while they are haploid under `asexual`. This means that, given all other parameters are kept constant, changing the `asexual` mode to `asexual` causes the genomes to double in size.
- The two chromosomes have additive effects. There is no dominance/recesiveness.

### RECOMBINATION_RATE

- float (0-1)
- Rate of recombination.
- This is only relevant under the `sexual` mode of reproduction.

## Genetic architecture

The genome of every individual is a 3D bitstring – a string of zeros and ones that can be organized in three dimensions: chromosome, locus and bit. Bits are the smallest units of the bitstring. Loci contain a list of bits which are converted into one real number that represents some quantitative, phenotypic value. Multiple loci encode for multiple phenotypic traits. A chromosome contains a list of loci that encode for all phenotypic traits of an individual. Multiple chromosomes can be added together to compute the final phenotypic trait of an individual.

### BITS_PER_LOCUS

- int (1+)
- Number of bits per locus.
- When the number of bits per locus is higher, the phenotypic traits can take on more different real values, making the phenotypic trait more granular. It also increases the computational load.

### MUTATION_RATIO

- float (0+)
- Ratio of 0-to-1 mutations to 1-to-0 mutations.
- Each bit in a bitstring can take on values 0 or 1. When a mutation occurs, the value of a bit flips. This parameter is useful to set the ratio of detrimental vs beneficial or forward vs backward mutations; depending on the genetic architecture.

## Pleiotropy

### PHENOMAP_SPECS

- [], [str, int, str, str, str]
- Specification of pleiotropic effects.
- This is a complex parameter, a list of 5-member sublists. If it is empty, there is no pleiotropy; thus every locus affects only one life history trait. Each sublist will essentially define an active trait and a passive trait (or a list of passive traits). Active traits are pleiotropic – they have an additional effect on another trait(s) – the passive trait(s). Each sublist has a fixed 5-member structure:
  1. Active trait (`surv`, `repr`, `muta`, `neut`).
  2. Age of the active trait.
  3. Passive trait (`surv`, `repr`, `muta`, `neut`).
  4. Age scope of the passive trait.
  5. Effect size.
- For example, a sublist `["surv", 5, "surv", "15", "-0.1"]` will append a detrimental effect to the phenotypic trait of survival at age 5 so that it will now also decrease the survival at age 15 by 10% of its value (so if the survival at age 5 was 90%, the survival at age 15 is decreased by 9%).
- The detrimental effect can also be in another trait. For example, in `["surv", 12, "repr", "12", "-0.2"]`, the survival at age 12 decreases the reproduction rate at age 12 by 20% of the survival probability.
- The effect can also span a range of ages. For example, in `["surv", 13, "repr", "13-16", "-0.2"]`, the survival at age 13 decreases the reproduction rate at ages 13, 14, 15 and 16, each by 20% of the survival probability at age 13.
- Obviously, the active trait does not have to be survival. For example, in `["repr", 13, "surv", "13-16", "-0.2"]`, the traits are reversed, so that the reproduction at age 13 affects the survival at ages 13, 14, 15 and 16.
- Note that loci encoding for the neutral trait (`neut`) can also be imbued with additional phenotypic traits (even though that can render them non-neutral), so `["neut", 1, "surv", "1", "0.1"]` makes the first neutral locus increase survival by 10% of the neutral locus value. Note that the neutral loci also have values, but these are usually not mapped onto any phenotypic traits (thus they are neutral).
- Here is an example of a valid parameter that makes early survival induce loss of survival probability later in life:
  ```sh
  PHENOMAP_SPECS: [
      ["surv", 1, "surv", "11", "-0.1"],
      ["surv", 2, "surv", "12", "-0.2"],
      ["surv", 3, "surv", "13", "-0.3"],
      ["surv", 4, "surv", "14", "-0.4"],
      ["surv", 5, "surv", "15", "-0.5"],
  ]
  ```
- In essence, this parameter can be used to configure the effect of any locus on any trait.

## Trait architecture

The genome of each individual encodes for three mutable traits: survival (`surv`), reproduction (`repr`) and neutral loci (`neut`). The following parameters customize some trait properties. These four codes replace the \_{trait}\_ substring in the parameter names (e.g. `G\_surv\_evolvable`).

### G\_{trait}\_evolvable

- bool
- Is the trait evolvable?
- If it is, it is individual-specific, thus it can differ across individuals. If it is not, it is equal across individuals and ages. Its value is set to `G\_{trait}\_initial`.

### G\_{trait}\_agespecific

- bool
- Can the trait evolve age-specific values?
- This can only be set to `True` if the trait is evolvable. If it is set to `True`, it can take different values across the lifetime of an individual. If it is set to `False`, it is constant throughout the individual's life but it can differ across individuals.

### G\_{trait}\_interpreter

- binary, uniform, switch, exp, binary_exp, binary_switch
- How is the bitstring interpreted into a phenotypic value?
- The mathematical definitions and properties are available [here](https://github.com/valenzano-lab/aegis/blob/v2/src/aegis/modules/interpreter.py).

### G\_{trait}\_lo

- float (0-1)
- The minimum phenotypic value.
- Every individual will have that phenotypic trait at least at that level throughout their whole lives.

### G\_{trait}\_hi

- float (0-1)
- The maximum phenotypic value.
- Every individual will have that phenotypic trait at most at that level throughout their whole lives. This can, for example, be useful in limiting the maximum reproductive rate.

### G\_{trait}\_initial

- float (0-1)
- Fraction of bits that are 1 in the newly initialized population.
- The effect of this parameter depends on the values of other parameters concerning the trait.

## Miscellaneous

### MAX_LIFESPAN

- int (1+)
- Maximum number of stages that an individual can survive for.
- If an individual reaches this age, it will be removed from the population even though it has not died from any intrinsic (genetic) or extrinsic (density-dependent) effect. Usually, one should keep this value high enough that no individual reaches it, but also low enough to prevent computational burden.

### ENVIRONMENT_CHANGE_RATE

- int (0+)
- Number of stages that pass between a change in the environmental map.
- The environmental map is used to shift the fitness landscape with time. In essence, it flips the interpretation of certain bits making a previously beneficial mutation a detrimental one, and vice versa. This is useful if one wants to keep the population in an ever evolving state, not reaching equilibrium because the fitness peak is shifting. Also, it can be used to induce sweeps.
