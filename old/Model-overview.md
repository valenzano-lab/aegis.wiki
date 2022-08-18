The simulation progresses step-wise, in stages.
During every stage, three core events occur:

- death from starvation
- death from genetics
- reproduction (+ mutation, recombination)

These events ensure that conditions for evolution are met and result in a coevolution of survival and reproduction rates adapted to the environment set by the parameters. Depending on the parametrization, other events can occur:

- season shift and egg hatching
- environmental shift

## Death from starvation

Due to reproduction, population grows with every stage. When the population size exceeds the parameter `MAX_POPULATION_SIZE`, the population enters starvation mode which causes some individuals to die. The parameter `OVERSHOOT_EVENT` can be used to configure the timing and the targeting of the starvation victims.

When `OVERSHOOT_EVENT` is set to `starvation`, `cliff` or `tradmill_random`, every individual has equal probability of being eliminated; on the other hand, other values introduce a bias into the choice of the individual to kill. When it is set to `treadmill_zoomer`, the youngest individuals are targeted first; when it is `treadmill_boomer`, the oldest individuals are targeted first.

Another dimension by which the values for `OVERSHOOT_EVENT` differ is the timing of the elimination. For all values but `starvation`, the number of individuals eliminated once the threshold is exceeded is exactly equal to the excess; thus, after the elimination the population will be at the maximum size limit. On the other hand, when it is set to `starvation`, some individuals are removed from the population but that number might not be high enough to bring the population size below the threshold. In that case, the elimination will continue during next stages as well, as long as the threshold is exceeded. Furthermore, the number of individuals eliminated will increase every subsequent stage in which starvation is triggered.

If `OVERSHOOT_EVENT` is set to `cliff`, `CLIFF_SURVIVORSHIP` determines the proportion of the population that survives the cliff.

## Death from genetics

At every stage, each individual is subjected to an age-specific probability to die that is encoded in their respective genomes.

## Reproduction

At every stage, each individual reproduces at their respective age-specific probability encoded in their genomes.

The mode of reproduction (sexual, asexual) is specified by the `REPRODUCTION_MODE` parameter.

Genomes of reproducing individuals will be mutated before being passed onto their offspring. The number of mutations introduced will depend on the general mutation rate set by `G_muta_initial` and the ratio of 0-to-1 mutations to 1-to-0 mutations set by `MUTATION_RATIO`. (Mutation rate can also be an individual-specific evolvable trait or even an age-specific trait.)

If reproduction is asexual, each reproducing individual will produce one offspring. If it is sexual, each reproducing individual will emit two recombined gametes, passed onto two offsprings. The rate of recombination is set by `RECOMBINATION_RATE` parameter.

## Season shift and egg hatching

AEGIS can also simulate non-overlapping generations. This can be done by setting the `STAGES_PER_SEASON` - number of stages per generation - to a value higher than zero. When generations are non-overlapping, all offspring are saved as eggs, separate from the population. This means that there is no population growth nor starvation. Once the season is up, all remaining living individuals are eliminated and the saved eggs are _hatched_ into young living individuals and a new season starts.


## Environmental shift

When the environment changes, the fitness associated with each phenotype can change. This can be used to induce periodic selective pressures. The frequency of environment changes can be controlled by the parameter `ENVIRONMENT_CHANGE_RATE`.