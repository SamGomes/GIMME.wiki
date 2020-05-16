The first implementation of [SimpleConfigsGen](https://github.com/SamGomes/GIMME/wiki/SimpleConfigsGen). It uses a [PersonalityEstAlg](https://github.com/SamGomes/GIMME/wiki/PersonalityEstAlg) to estimate all players' personalities, before averaging them for each group [InteractionProfile](https://github.com/SamGomes/GIMME/wiki/InteractionProfile).

_Note: Currently, does not extend [SimpleConfigsGen](https://github.com/SamGomes/GIMME/wiki/SimpleConfigsGen)_


# Constructor and Attributes

### Constructor

```python 
SimpleConfigsGenVer1(playerModelBridge, regAlg, persEstAlg, preferredNumberOfPlayersPerGroup,  numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, qualityWeights, allPlayersInited)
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
Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 

(No more additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg))