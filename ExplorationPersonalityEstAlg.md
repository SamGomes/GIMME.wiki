![PersonalityEstAlg](https://github.com/SamGomes/GIMME/wiki/Images/PersonalityEstAlg.png)

ExplorationPersonalityEstAlg is a personality estimation algorithm which values the exploration of the players' possible preferences.  

# Constructor and Attributes

### Constructor

```python 
ExplorationPersonalityEstAlg(playerModelBridge: PlayerModelBridge, interactionsProfileTemplate: InteractionsProfile, regAlg: RegressionAlg, qualityWeights: PlayerCharacteristics)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |
| interactionsProfileTemplate: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | A template for creating new profiles. The template acts as a facilitator to not only the number of interaction dimensions to be considered, but also their designations. |
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | - | The regression algorithm to be used in the adaptation iterations |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |


# Methods

```python 
updateEstimates(): void
```
### Description
Updates the personality estimates of all players, directly accessing their models.
#

```python 
calcQuality(state: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)): float
```
### Description
(Auxiliary) Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 
