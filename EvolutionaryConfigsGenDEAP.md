![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It uses the simple genetic algorithm implementation present in the [DEAP](https://github.com/deap/deap) library to optimize the generation of group configurations and preferences. 
The big advantage of using this algorithm instead of the previous ones is that it does not exclusively explore new solutions, it also exploits the current ones. This allows it to perform slightly better than the other non-bootstrapped stochastic approaches.  


# Genetic Operators

### Selection
### Crossover
### Mutation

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
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | - | The regression algorithm used to predict new states from the existing ones |
| numberOfConfigChoices: int | 100 | The number of configurations to generate, from where to choose the best one. |
| fitnessWeights: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | PlayerCharacteristics(ability=0.5, engagement=0.5) | Weights to consider when calculating the quality of predicted group states (same function as _qualityWeights_ in other classes) |
| numMutations: int | 4 | The number of allowed mutations whenever the mutation operator is selected |
| probOfMutation: float | 0.1 | The probability of selecting the mutation operator |
| numFitSurvivors: int | ⌈numberOfConfigChoices/2⌉ | The number of allowed survivors between iterations |

(No more additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )

# Methods

```python 
initPopulation(): void
```
### Description
Internal method used to initialize the population (create random group configurations and profiles).

#

```python 
fitnessSort(): void
```
### Description
Internal method used to sort the individuals of the population (group configurations and their profiles).

(No more additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )
