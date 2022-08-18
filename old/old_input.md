<table width=100%>
<tr><th colspan=2>General</th></tr>
<tr><td>STAGES_PER_SIMULATION_</td><td>Number of stages simulated.</td></tr>
<tr><td>RANDOM_SEED_</td><td>Number to initialize a pseudorandom number generator. Use to control reproducibility.</td></tr>
</table>
<table>
<tr><th colspan=2>Data recording</th></tr>
<tr><td>LOGGING_RATE_</td><td>The frequency of reporting the progress in the terminal.</td></tr>
<tr><td>PICKLE_RATE_</td><td>The frequency of saving a data package that can be used to initialize other simulations.</td></tr>
<tr><td>SNAPSHOT_RATE_</td><td>The frequency of saving genomic and phenotypic data of the whole population.</td></tr>
<tr><td>VISOR_RATE_</td><td>The frequency of saving data used for visualization.</td></tr>
<tr><td>POPGENSTATS_RATE_</td><td>The frequency of saving population genetic metrics.</td></tr>
<tr><td>POPGENSTATS_SAMPLE_SIZE_</td><td>Population sample size that is used to compute population genetic metrics.</td></tr>
</table>
<table>
<tr><th colspan=2>Overcrowding</th></tr>
<tr><td>MAX_POPULATION_SIZE</td><td>Maximum population size that does not experience negative density effects.</td></tr>
<tr><td>OVERSHOOT_EVENT</td><td>The distribution of negative density effects within the population.</td></tr>
<tr><td>CLIFF_SURVIVORSHIP</td><td></td></tr>
<tr><td>STAGES_PER_SEASON</td><td>Duration of a season. Use to make populations annual and non-overlapping or non-annual and overlapping.</td></tr>
</table>
<table>
<tr><th colspan=2>Reproduction</th></tr>
<tr><td>MATURATION_AGE</td><td>Minimum age of reproduction.</td></tr>
<tr><td>REPRODUCTION_MODE</td><td>Sexual or asexual.</td></tr>
<tr><td>RECOMBINATION_RATE</td><td></td></tr>
</table>
<table>
<tr><th colspan=2>Genetic architecture</th></tr>
<tr><td>BITS_PER_LOCUS</td><td></td></tr>
<tr><td>MUTATION_RATIO</td><td>Ratio of 0&rarr;1 mutations to 1&rarr;0 mutations.</td></tr>
</table>
<table>
<tr><th colspan=2>Pleiotropy</th></tr>
<tr><td>PHENOMAP_SPECS</td><td>Specification of pleiotropic effects.</td></tr>
</table>
<table>
<tr><th colspan=2>Trait architecture</th></tr>
<tr><td>G_{trait}_evolvable</td><td>Is the trait evolvable?</td></tr>
<tr><td>G_{trait}_agespecific</td><td>Can the trait evolve age-specific values?</td></tr>
<tr><td>G_{trait}_interpreter</td><td>How is the bitstring interpreted into a phenotypic value?</td></tr>
<tr><td>G_{trait}_lo</td><td>Minimum trait value.</td></tr>
<tr><td>G_{trait}_hi</td><td>Maximum trait value.</td></tr>
<tr><td>G_{trait}_initial</td><td>Fraction of bitstring that is 1 in the initial population.</td></tr>
</table>
<table>
<tr><th colspan=2>Miscellaneous</th></tr>
<tr><td>MAX_LIFESPAN</td><td>Maximum attainable lifespan.</td></tr>
<tr><td>ENVIRONMENT_CHANGE_RATE</td><td></td></tr>
<table>


### General

|                        |                                                                                       |
| :--------------------- | :------------------------------------------------------------------------------------ |
| STAGES*PER_SIMULATION* | Number of stages simulated.                                                           |
| RANDOM*SEED*           | Number to initialize a pseudorandom number generator. Use to control reproducibility. |

### Data recording

|                          |                                                                                          |
| :----------------------- | :--------------------------------------------------------------------------------------- |
| LOGGING*RATE*            | The frequency of reporting the progress in the terminal.                                 |
| PICKLE*RATE*             | The frequency of saving a data package that can be used to initialize other simulations. |
| SNAPSHOT*RATE*           | The frequency of saving genomic and phenotypic data of the whole population.             |
| VISOR*RATE*              | The frequency of saving data used for visualization.                                     |
| POPGENSTATS*RATE*        | The frequency of saving population genetic metrics.                                      |
| POPGENSTATS*SAMPLE_SIZE* | Population sample size that is used to compute population genetic metrics.               |

### Overcrowding

|                     |                                                                                                         |
| :------------------ | :------------------------------------------------------------------------------------------------------ |
| MAX_POPULATION_SIZE | Maximum population size that does not experience negative density effects.                              |
| OVERSHOOT_EVENT     | The distribution of negative density effects within the population.                                     |
| CLIFF_SURVIVORSHIP  | The fraction of the population that survives the _cliff_ density effect.                       |
| STAGES_PER_SEASON   | Duration of a season. Use to make populations annual and non-overlapping or non-annual and overlapping. |

### Reproduction

|                    |                              |
| :----------------- | :--------------------------- |
| MATURATION_AGE     | Minimum age of reproduction. |
| REPRODUCTION_MODE  | Sexual or asexual.           |
| RECOMBINATION_RATE |

### Genetic architecture

|                |                                                    |
| :------------- | :------------------------------------------------- |
| BITS_PER_LOCUS |
| MUTATION_RATIO | Ratio of 0&rarr;1 mutations to 1&rarr;0 mutations. |

### Pleiotropy

|                |                                       |
| :------------- | :------------------------------------ |
| PHENOMAP_SPECS | Specification of pleiotropic effects. |

### Trait architecture

There are three mutable traits: survival (`surv`), reproduction (`repr`) and mutation (`muta`). These three codes replace the _{trait}_ substring in the parameter names (e.g. `G_surv_evolvable`).
| | |
|:--------- | :------------ |
| G*{trait}\_evolvable | Is the trait evolvable?
| G*{trait}_agespecific | Can the trait evolve age-specific values?
| G_{trait}_interpreter | How is the bitstring interpreted into a phenotypic value?
| G_{trait}_lo | Minimum trait value.
| G_{trait}_hi | Maximum trait value.
| G_{trait}\_initial | Fraction of bitstring that is 1 in the initial population.

### Miscellaneous

|                         |                              |
| :---------------------- | :--------------------------- |
| MAX_LIFESPAN            | Maximum attainable lifespan. |
| ENVIRONMENT_CHANGE_RATE |                     | 




- `none` means empty input
- `bool` means true or false
- `int (0+)` means that non-negative integers (0, 1, 2,...) constitute a valid input
- `{trait}` can be `surv`, `repr` or `muta`
