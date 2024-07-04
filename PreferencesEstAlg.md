![PreferencesEstAlg](https://github.com/SamGomes/GIMME/wiki/Images/PreferencesEstAlg.drawio.png)

PreferencesEstAlg is an abstract base class for the algorithms estimating players' preferences. These algorithms are called to make predictions about the preferences of players while performing some of the [group organization algorithms](https://github.com/SamGomes/GIMME/wiki/StochasticHillclimberConfigsGen). For instance, while some use this additional process to inform the attribution of group interaction profiles, [our genetic algorithm](https://github.com/SamGomes/GIMME/wiki/EvolutionaryConfigsGenAlg) does not need it.

# Constructor and Attributes

### Constructor
```python 
+ PreferencesEstAlg(playerModelBridge: PlayerModelBridge): void
```

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the player data storage. |


# Methods
```python 
+ updateEstimates(): void
```
### Description
_(abstract)_ Updates the preference estimates of all players, directly accessing their storage.

