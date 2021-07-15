![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). Used mainly for the preliminary simulations testing different estimator parameters. It is a derivative of [PureRandomSearchConfigsGen](https://github.com/SamGomes/GIMME/wiki/PureRandomSearchConfigsGen) that uses the real preferences and evolution of the players instead of the predictions of [Regression Algorithms](https://github.com/SamGomes/GIMME/wiki/RegressionAlg).

# Constructor and Attributes

### Constructor

```python 
AccuratePRSConfigsGen(playerModelBridge, interactionsProfileTemplate, simulationFunc, numberOfConfigChoices, preferredNumberOfPlayersPerGroup, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, qualityWeights)
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| simulationFunc: _function(playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge), profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile), playerId: int)_ | - | A reference to the function which simulates new states for players |
| numberOfConfigChoices: int | 100 | The number of configurations to generate, from where to choose the best one. |
| qualityWeights: PlayerCharacteristics | (ability: 0.5, engagement: 0.5) | The importance given to each player characteristic when computing the quality of a configuration |
| currIteration: int | 0 | The order number of the current iteration. |


(No more additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )




# Methods

```python 
updateCurrIteration(currIteration: int): void
```
### Description
Updates the current iteration value, which can be required to compute players' progress.
# 

```python 
calcQuality(state: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)): float
```
### Description
Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 


# Method Overrides
```python 
init(): void
```
### Description 
Initializes currIteration to 0.
#

```python 
organize(): int[][]
```

