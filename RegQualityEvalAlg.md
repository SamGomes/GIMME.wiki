![RegQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/RegQualityEvalAlg.drawio.png)

This class is a child of [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg) and abstracts regression-based quality evaluation of a group. This implies using a regression method to infer a new learner state from a given interactions profile and evaluating the quality of that state.

# Constructor and Attributes

### Constructor

```python 
+ RegQualityEvalAlg(playerModelBridge: PlayerModelBridge, qualityWeights: PlayerCharacteristics = {ability = 0.5, engagement = 0.5}): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the player data storage. |
| qualityWeights: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | {ability = 0.5, engagement = 0.5} | The importance given to each characteristic when computing the quality of a state. |


# Methods

This class overrides ```isTabular()```. For this algorithm, ```isTabular()``` method returns ```False```.