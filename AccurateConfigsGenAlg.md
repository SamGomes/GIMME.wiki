![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It is similar to GIMMEConfigsGen, but uses a simulation function to calculate the next states of the players instead of using a [Regression Algorithm]. Can be seen as a generalization of GIMMEConfigsGen.

# Constructor and Attributes

### Constructor

```python 
PseudoOptimalConfigsGenAlg(numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, preferredNumberOfPlayersPerGroup, fitnessWeights, simulationFunc)
```

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| simulationFunc: _function(playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge), profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile), playerId: int)_ | - | A reference to the function which simulates new states for players |


# Methods
(No additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )