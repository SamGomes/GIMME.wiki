![PersonalityEstAlg](https://github.com/SamGomes/GIMME/wiki/Images/PersonalityEstAlg.png)

PersonalityEstAlg is an abstract base class for the personality estimation algorithms. These algorithms are called to make predictions about the inherent preferences of players while performing some of the group organization algorithms. For instance, while (e.g. [some of our local-search inspired approaches](https://github.com/SamGomes/GIMME/wiki/StochasticHillclimberConfigsGen)) use this additional process to bias profiles creation, [our genetic algorithm](https://github.com/SamGomes/GIMME/wiki/EvolutionaryConfigsGenDEAP) does not need it.

# Constructor and Attributes

### Constructor

```python 
PersonalityEstAlg(playerModelBridge: PlayerModelBridge)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |


# Methods

```python 
updateEstimates(): void
```
### Description
Updates the personality estimates of all players, directly accessing their models.

