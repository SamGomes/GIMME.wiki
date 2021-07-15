![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains the procedure for a formation of group organizations inspired by the Pure Random Search algorithm (see this [paper](https://pure.tue.nl/ws/portalfiles/portal/4396577/7101031.pdf) for more information about Pure Random Search). 
The algorithm generates and tests the quality of ```numberOfConfigChoices``` different random configurations, and selects the best. 

For each group in each configuration, the search considers the strong heuristic that the optimal profile for each group can be achieved by averaging the profiles of the players of that group. 
This may not be the case when players have different learning rates or some preferences synergize with other preferences, and may lead the algorithm to easily get stuck in a sub-optimal group configuration.
A [PersonalityEstAlg](https://github.com/SamGomes/GIMME/wiki/PersonalityEstAlg) is used to estimate all players' preferences, before averaging them. 

This algorithm is described in our research as an adequate initial approach to explore. 
The optimization is naïvely performed per-iteration and minimal data is stored among iterations. 
As previously described, this may entail sub-optimal convergence but it is a simple way to assure adaptation to dynamic environments.


# Constructor and Attributes

### Constructor

```python 
StochasticHillclimberConfigsGen(playerModelBridge, interactionsProfileTemplate, regAlg, persEstAlg, numberOfConfigChoices, preferredNumberOfPlayersPerGroup, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, qualityWeights)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | - | The regression algorithm to be used in the adaptation iterations |
| persEstAlg: [PersonalityEstAlg](https://github.com/SamGomes/GIMME/wiki/PersonalityEstAlg) | - | The algorithm used to build players' personality estimates |
| numberOfConfigChoices: int | 100 | The number of configurations to generate, from where to choose the best one. |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |

(No more additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg))

# Methods
```python 
calcQuality(state: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)): float
```
### Description
(Auxiliary) Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 


# Method Overrides
```python 
organize(): int[][]
```
