![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

[ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) is an abstract base class for the group organization algorithms. These algorithms are usually called coalition structure generation algorithms.
GIMME currently implements a few of them, such as: a purely random generator; an exploratory algorithm which does not save any information between iterations; a genetic driven approach (still to be fully implemented); etc...  

# Constructor and Attributes

### Constructor

```python 
ConfigsGenAlg(numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, preferredNumberOfPlayersPerGroup, fitnessWeights, regAlg)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |
| numberOfConfigChoices: int | 100 | The connector for the tasks data model |
| minNumberOfPlayersPerGroup: int | 2 | The minimum group size to consider |
| maxNumberOfPlayersPerGroup: int | 5 | The maximum group size to consider |
| preferredNumberOfPlayersPerGroup: int | None | A preferred group size to consider. When filled, the configurations will follow a fixed group size (with the few smaller groups containing the remaining players) |
| configSizeFreqs: int[] | - | The number of times each configuration size was generated (for statistic purposes) |
| groupSizeFreqs: int[] | - | The number of times each group size was generated (for statistic purposes) |


# Methods

```python 
reset(): void
```
### Description
Abstract method used to reset the configuration algorithm if data is stored between iterations. Nothing is done otherwise.

# 
```python 
organize(): int[][]
```
### Description
Actually performs the group organization and returns a group configuration (or coalition structure).
# 

```python 
updateMetrics( generatedConfig: int[][] ) : void
```
### Description
Updates groupSizeFreqs and configSizeFreqs.

|Name: expected type| Default value | Description|
|----------------------------------------------|-------------------------|------------------------------------------------------------|
| generatedConfig: int[][] | - | The generated group organization |
# 


# Example

```python
configsAlg = SimpleConfigsGen(playerBridge, regAlg = KNNRegression(playerBridge, 5), numberOfConfigChoices=100, preferredNumberOfPlayersPerGroup = 4, qualityWeights = PlayerCharacteristics(ability=0.5, engagement=0.5))
print(configsAlg.organize())

# Example return for a 10 player class: {'groups': [[6, 0, 2, 7], [1, 5, 4, 3], [9, 8]], 'profiles': 
#[<InteractionsProfile.InteractionsProfile object at 0x7f426050bad0>, <InteractionsProfile.InteractionsProfile object 
#at 0x7f426050bb10>, <InteractionsProfile.InteractionsProfile object at 0x7f426050bcd0>], 'avgStates': 
#[<PlayerStructs.PlayerState object at 0x7f426050bb50>, <PlayerStructs.PlayerState object at 0x7f426050bc10>, 
#<PlayerStructs.PlayerState object at 0x7f426050bbd0>]}
```