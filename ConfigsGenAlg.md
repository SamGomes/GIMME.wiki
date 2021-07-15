![ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/ConfigsGenAlg.png)

[ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) is an abstract base class for the group organization algorithms. These algorithms are usually called coalition structure generation algorithms.
GIMME currently implements a few of them, such as: a purely random generator; an exploratory algorithm which does not save any information between iterations; a genetic driven approach (still to be fully implemented); etc...  

_Note: Some of these approaches were renamed since the current master deployment._

# Constructor and Attributes

### Constructor

```python 
ConfigsGenAlg(numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, preferredNumberOfPlayersPerGroup, fitnessWeights, regAlg)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |
| interactionsProfileTemplate: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | A template for creating new profiles. The template acts as a facilitator to not only the number of interaction dimensions to be considered, but also their designations. |
| preferredNumberOfPlayersPerGroup: int | None | A preferred group size to consider. When filled (=/= None), the configurations will try following a fixed group size (with the few smaller groups containing the remaining players) |
| minNumberOfPlayersPerGroup: int | 2 | The minimum group size to consider |
| maxNumberOfPlayersPerGroup: int | 5 | The maximum group size to consider |


# Methods


```python 
init(): void
```
### Description
Abstract method to be used for initializing a configuration algorithm if data is stored between iterations.
# 

```python 
reset(): void
```
### Description
Abstract method to be used for resetting the configuration algorithm if data is stored between iterations.
# 

```python 
organize(): int[][]
```
### Description
Abstract method to be used for performing group organization and returning a group configuration (or coalition structure).
# 


```python 
randomConfigGenerator(playerIds, minNumGroups, maxNumGroups): void
```
### Description
An auxiliary method which generates a random group configuration.
# 

```python 
updateMetrics( generatedConfig: int[][] ) : void
```
### Description
An auxiliary method to update group organization performance metrics.
# 

# Example

```python

regAlg = KNNRegression(playerModelBridge = playerBridge, numberOfNNs = 5)
intProfTemplate2D = InteractionsProfile(dimensions = {"dim_0": 0, "dim_1": 0})

configsAlg = PureRandomSearchConfigsGen(
	playerModelBridge = playerBridge, 
	interactionsProfileTemplate = intProfTemplate2D.generateCopy(), 
	regAlg = regAlg, 
	persEstAlg = ExplorationPreferencesEstAlg(
		playerModelBridge = playerBridge, 
		interactionsProfileTemplate = intProfTemplate2D.generateCopy(), 
		regAlg = regAlg,
		numTestedPlayerProfiles = numTestedPlayerProfilesInEst, 
		qualityWeights = PlayerCharacteristics(ability=0.5, engagement=0.5)), 
	numberOfConfigChoices = numberOfConfigChoices, 
	preferredNumberOfPlayersPerGroup = preferredNumberOfPlayersPerGroup, 
	qualityWeights = PlayerCharacteristics(ability=0.5, engagement=0.5)
)

print(configsAlg.organize())

# Example return for a 10 player class: {'groups': [[6, 0, 2, 7], [1, 5, 4, 3], [9, 8]], 'profiles': 
#[<InteractionsProfile.InteractionsProfile object at 0x7f426050bad0>, <InteractionsProfile.InteractionsProfile object 
#at 0x7f426050bb10>, <InteractionsProfile.InteractionsProfile object at 0x7f426050bcd0>], 'avgStates': 
#[<PlayerStructs.PlayerState object at 0x7f426050bb50>, <PlayerStructs.PlayerState object at 0x7f426050bc10>, 
#<PlayerStructs.PlayerState object at 0x7f426050bbd0>]}
```