![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It is similar to SimpleConfigsGen, but uses a simulation function to calculate the next states of the players instead of using a [Regression Algorithm]. Can be seen as a derivative of SimpleConfigsGen.

# Constructor and Attributes

### Constructor

```python 
AccurateConfigsGenAlg(numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, preferredNumberOfPlayersPerGroup, fitnessWeights, simulationFunc)
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | KNNRegression( playerModelBridge, 5 ) | The regression algorithm to be used in the adaptation iterations |
| numberOfConfigChoices: int | 100 | The number of configurations to generate, from where to choose the best one. |
| simulationFunc: _function(playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge), profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile), playerId: int)_ | - | A reference to the function which simulates new states for players |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |



# Methods
(No additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )