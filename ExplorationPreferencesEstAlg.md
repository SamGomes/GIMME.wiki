![ExplorationPreferencesEstAlg](https://github.com/SamGomes/GIMME/wiki/Images/ExplorationPreferencesEstAlg.drawio.png)

ExplorationPreferencesEstAlg is an algorithm that explores different players' possible preferences, and picks the best one. It acts in a similar way to [PureRandomSearchConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/PureRandomSearchConfigsGenAlg), in the sense that it tests several profiles and picks the one found closer to the real preference of a learner. 

# Constructor and Attributes

### Constructor

```python 
+ ExplorationPreferencesEstAlg(
        playerModelBridge: PlayerModelBridge,
        interactionsProfileTemplate: InteractionsProfile,
        qualityEvalAlg: QualityEvalAlg,
        numTestedPlayerProfiles: int): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model. |
| interactionsProfileTemplate: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | A template for creating new profiles. The template acts as a facilitator to not only the number of interaction dimensions to be considered, but also their designations. |
| qualityEvalAlg: [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg) | - | The regression algorithm to be used in the adaptation iterations. |
| numTestedPlayerProfiles: int | 100 | The number of tested profiles when determining each learner's preference. |


# Methods

Overrides ```updateEstimates()``` (see [PreferencesEstAlg](https://github.com/SamGomes/GIMME/wiki/PreferencesEstAlg)).