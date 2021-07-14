![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It uses the simple genetic algorithm (GA) implementation present in the [DEAP](https://github.com/deap/deap) library to optimize the generation of group configurations and preferences. 
A summarized description of GAs is given in the following [website](https://www.geeksforgeeks.org/genetic-algorithms/).
The big advantage of using this algorithm instead of the previous ones is that it does not exclusively explore new solutions, it also exploits the current ones. This allows it to perform slightly better than the other non-bootstrapped stochastic approaches.  

_Note: This algorithm is still in development, and is not included in the main (master) branch yet. This description is a draft, and the current implementation may differ._

# Genetic Structures and Operators


### Individual Representation
An individual is represented using two attributes. A group configuration, and a set of InteractionProfiles, one for each group.

For example:
```python
<Individual> ind = [ 
   [
    [1,2,3,4], 
    [5,6,7,8], 
    [9,10,11,12], 
    [13,14,15,16]], 
   [
    <InteractionProfile: {0.86, 0.25}>, 
    <InteractionProfile: {0.12, 0.54}>,
    <InteractionProfile: {0.50, 0.21}>,
    <InteractionProfile: {0.14, 0.97}>
   ]
]
```

### Selection
The currently used selection algorithm is the tools.selTournament implemented by [DEAP](https://github.com/deap/deap).


### Crossover
The crossover operator works on two phases. 
Firstly, two group configurations are merged in a similar fashion to the method used in the following research [paper](https://www.sciencedirect.com/science/article/abs/pii/S0360131511002284).
Next, the profiles of each group are combined together using the tools.cxBlend method implemented by [DEAP](https://github.com/deap/deap).

### Mutation
Similar to the crossover operator, the mutation uses two distinct phases. 
For the group configuration, the mutation is performed as a crossover with a random configuration, with probability ```probOfMutationConfig```. 
For the profiles, there is a 50\% chance of each dimension decreasing or increasing by a random amount (these changes are currently capped to 0.1). The mutation of each dimension of each profile is computed with probability ```probOfMutationGIPs```.


### Fitness Calculation
The fitness is computed as the sum of all ability increases and engagement values of all players, since the last iteration (weighted by ```qualityWeights```).


# Constructor and Attributes

### Constructor

```python 
EvolutionaryConfigsGenDEAP(playerModelBridge: PlayerModelBridge, interactionsProfileTemplate: InteractionsProfile, regAlg: RegressionAlg, 
preferredNumberOfPlayersPerGroup: int, minNumberOfPlayersPerGroup: int, maxNumberOfPlayersPerGroup: int, qualityWeights: PlayerCharacteristics, 
initialPopulationSize: int, numberOfEvolutionsPerIteration: int, 
probOfCross: float, probOfMutation: float, probOfMutationConfig: float, probOfMutationGIPs: float, numFitSurvivors: int)
```

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | - | The regression algorithm used to predict new states from the existing ones. |
| numberOfEvolutionsPerIteration: int | 50 | The number of genetic iterations to perform each time the GA is executed (```organize``` is called). |
| initialPopulationSize: int | 200 | The number of individuals to generate before the first genetic iteration. |
| qualityWeights: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | PlayerCharacteristics(ability=0.5, engagement=0.5) | Weights to consider when calculating the quality of predicted group states (same function as _qualityWeights_ in other classes). |
| probOfCross: float | 0.7 | The probability of selecting the cross operator. |
| probOfMutation: float | 1.0 (because of the values below) | The probability of selecting the mutation operator. |
| probOfMutationConfig: float | 0.05 | The probability of mutating the group configurations within the mutation operator. |
| probOfMutationGIPs: float | 0.05 | The probability of mutating the group profiles within the mutation operator. |
| numFitSurvivors: int | 10 | The number of allowed survivors between genetic iterations. |
| pop: \<Population\> | - | The current population as represented by DEAP. |
| hof: \<Hall of Fame\> | - | The current best solutions as represented by DEAP. |

(No more additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )

# Methods

```python 
resetGenAlg(): void
```
### Description
Resets the population and current best solutions of the GA. Currently called before the GA execution in every ```organize```.

#

```python 
randomIndividualGenerator(playerIds: list<int>, maxNumGroups: int, minNumGroups: int): <Individual>
```
### Description
Internal method used to generate a random individual.

#

```python 
randomProfileGenerator(): InteractionsProfile
```
### Description
Internal method used to generate a random profile.

#

```python 
cxGIMME(<Individual>, <Individual>): [<Individual>, <Individual>]
```
### Description
Internal method implementing the crossover operator.


#

```python 
mutGIMME(<Individual>): [<Individual>]
```
### Description
Internal method implementing the mutation operator.

#

```python 
calcFitness(<Individual>): void
```
### Description
Internal method calculate an individual's fitness.

(No more additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )


