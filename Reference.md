This page introduces the technical aspects of AEGIS – what is the user [input](https://github.com/valenzano-lab/aegis/wiki/Reference#input), what is the algorithm's [output](https://github.com/valenzano-lab/aegis/wiki/Reference#output) and what the algorithm [does](https://github.com/valenzano-lab/aegis/wiki/Reference#model).

## [[Model]]

In this section you can read about the core idea of AEGIS as well as how it fits into the context of other related algorithms. For a more detailed account of the simulation – what exactly is being simulated and how – consult [[this page|Model]].

### Core idea

AEGIS is a simulator of life history evolution of age-structured populations — that is, as the simulation progresses, the survival and fertility curves of the simulated populations change. Those changes are caused by mutations that emerge and spread or recede in the population over time. The mutations are not somatic, accumulating over lifetimes of individuals but inherited or emerging during birth, present in individuals throughout their lives.

Though some mutations can rise in frequency to fixation and be carried by every individual, not every mutation is present in the whole population and, more importantly, every individual can have a unique combination of mutations — giving rise to individual-specific life histories. Individuals with fitter life histories (those with high probabilities to survive and to reproduce at ages when it matters for fitness) contribute more to the genetics of the offspring generations; and the sets of mutations carried by those fit individuals increase in frequency. This leads to the evolution of life history on the population level.

### Context

AEGIS is an evolutionary simulator closely related to a class of models called genetic algorithms. These models simulate the process of evolution to find good solutions to computational problems. Fundamentally, they generate a pool of potential solutions, encode them in a simple format (such as a bitstring) and then treat them as individuals in a population subjected to the process of evolution which arises from cycles of reproduction, recombination, crossover and mutation. As the population evolves and individuals become fitter, the solutions they represent increase in quality (i.e. they are closer to the optimal solution to the computational problem of interest).

However, genetic algorithms differ in one important aspect from AEGIS and that is in their use of artificial selection (selective breeding) — namely, after creating individuals (that represent solutions), genetic algorithms compute their fitness and then propagate high-fitness individuals while discarding the low-fitness individuals. This does not happen in AEGIS because it imposes no artificial selection — no preferential propagation or discarding of individuals; instead, the success of propagation depends on the individual-specific life histories as well as the life histories of other individuals present in the population. (Consequently, this means that the average fitness of a population in AEGIS can also decrease as simulation progresses.)

<!--  -->
<!--  -->
<!--  -->

## [[Input]]

In this section you can find a list of parameters and their short descriptions.
Detailed technical specifications can be found [[here|Input]].
Default parameter values can be found [here](https://github.com/valenzano-lab/aegis/blob/v2/src/aegis/parameters/default.yml).

| NAME                      | DESCRIPTION                                                                              |
| :------------------------ | :--------------------------------------------------------------------------------------- |
| STAGES_PER_SIMULATION\_   | Number of stages simulated.                                                              |
| RANDOM_SEED\_             | Number to initialize a pseudorandom number generator.                                    |
| LOGGING_RATE\_            | The frequency of reporting the progress in the terminal.                                 |
| PICKLE_RATE\_             | The frequency of saving a data package that can be used to initialize other simulations. |
| SNAPSHOT_RATE\_           | The frequency of saving genomic, phenotypic and demographic data of the whole population.|
| VISOR_RATE\_              | The frequency of saving data used for visualization.                                     |
| POPGENSTATS_RATE\_        | The frequency of saving population genetic metrics.                                      |
| POPGENSTATS_SAMPLE_SIZE\_ | Population sample size that is used to compute population genetic metrics.               |
| MAX_POPULATION_SIZE       | Maximum population size that does not experience negative density effects.               |
| OVERSHOOT_EVENT           | The distribution of negative density effects within the population.                      |
| CLIFF_SURVIVORSHIP        | The fraction of the population that survives the _cliff_ density effect.                 |
| STAGES_PER_SEASON         | Existence and duration of annual seasons.                                                |
| MATURATION_AGE            | Minimum age of reproduction.                                                             |
| REPRODUCTION_MODE         | Sexual or asexual.                                                                       |
| RECOMBINATION_RATE        | Rate of recombination.                                                                   |
| BITS_PER_LOCUS            | Granularity of phenotypic values.                                                        |
| MUTATION_RATIO            | Ratio of 0&rarr;1 mutations to 1&rarr;0 mutations.                                       |
| PHENOMAP_SPECS            | Specification of pleiotropic effects.                                                    |
| G\_{trait}\_evolvable     | Is the trait evolvable?                                                                  |
| G\_{trait}\_agespecific   | Can the trait evolve age-specific values?                                                |
| G\_{trait}\_interpreter   | How is the bitstring interpreted into a phenotypic value?                                |
| G\_{trait}\_lo            | Minimum trait value.                                                                     |
| G\_{trait}\_hi            | Maximum trait value.                                                                     |
| G\_{trait}\_initial       | Fraction of bits encoding the trait that are 1 in the initial population.                |
| MAX_LIFESPAN              | Maximum attainable lifespan.                                                             |
| ENVIRONMENT_CHANGE_RATE   | Rate at which the fitness landscape shifts.                                              |

<!--  -->
<!--  -->
<!--  -->

## [[Output]]

In this section you can find a list of output files and their short descriptions. Detailed technical specifications can be found [[here|Output]].

| NAME                         | DESCRIPTION                            |
| :--------------------------- | :------------------------------------- |
| genotypes.csv                | Average genome                         |
| phenotypes.csv               | Median phenotypic traits               |
| age_at_birth.csv             | Birth table                            |
| age_at_end_of_sim.csv        | Genetic death table                    |
| age_at_overshoot.csv         | Overcrowding death table               |
| age_at_season_shift.csv      | Season death table                     |
| cumulative_ages.csv          | Age structure                          |
| allele_frequencies.csv       | Allele frequencies                     |
| genotype_frequencies.csv     | Genotype frequecies                    |
| reference_genome_gsample.csv | Reference genome for SFS               |
| reference_genome.csv         | Reference genome for SFS               |
| sfs.csv                      | Site frequency spectra                 |
| simple.csv                   | Population genetics metrics            |
| pickles/{stage}              | Population initialization files        |
| demography/{stage}.feather   | Realized life histories of individuals |
| genotypes/{stage}.feather    | Genotypes of all individuals           |
| phenotypes/{stage}.feather   | Phenotypes of all individuals          |
| output-summary.json          | Final information about the simulation |
| phenomap.csv                 | Genotype to phenotype map              |
| progress.log                 | Execution information                  |

<!-- For uploading example files: https://stackoverflow.com/questions/9438197/how-to-upload-an-attachment-to-github-wiki -->
