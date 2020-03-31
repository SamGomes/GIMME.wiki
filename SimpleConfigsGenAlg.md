![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains the procedure for the formation of group organizations which optimizes the state of the players. The optimization is performed per-iteration and no data is stored among iterations. This entails slower convergence, but is a simple way to assure that re-adaptation to dynamic environments is faster.
Described as the best initial approach to explore. Details can be found in the [scientific paper where the model was defined](https://ieeexplore.ieee.org/abstract/document/8847962).

# Constructor and Attributes

### Constructor

```python 
SimpleConfigsGen(playerModelBridge, regAlg, preferredNumberOfPlayersPerGroup,  numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, qualityWeights, allPlayersInited)
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | KNNRegression(playerModelBridge, 5) | The regression algorithm to be used in the adaptation iterations |
| numberOfConfigChoices: int | 100 | The number of configurations to generate, from where to choose the best one. |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |
| allPlayersInited: bool | True | When False, the groups are formed randomly instead, as it represents a state where players are still forming their states.|

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | KNNRegression(playerModelBridge, 5) | The regression algorithm to be used in the adaptation iterations |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |
| allPlayersInited: bool | True | When False, the groups are formed randomly instead, as it represents a state where players are still forming their states.|

# Methods

```python 
areAllPlayersInited(areAllPlayersInited: bool): void
```
### Description
Sets the attribute ```allPlayersInited```.
# 

(No more additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )