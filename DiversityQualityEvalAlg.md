![DiversityQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/DiversityQualityEvalAlg.png)

This class is a child of [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg). It contains the procedure for testimating the quality of a group based on the diversity of its members' personalities.

# Constructor and Attributes

### Constructor

```python 
+ DiversityQualityEvalAlg(playerModelBridge: PlayerModelBridge, diversityWeight: decimal): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: PlayerModelBridge | - | The connector for the player data storage. |
| diversityWeight: decimal | - | An attribute allowing the algorithm to value diversity or alignment. |


# Methods

```python 
+ isTabular(): bool
```
### Description
For this algorithm, this method returns ```False```.
#

```python 
+ isGroupPredict(): bool
```
### Description
For this algorithm, this method returns ```True```.
#

```python 
- getPersonalitiesListFromPlayerIds(groupIds: int[]): PlayerPersonality[]
```
### Description
_(auxiliary)_ A method that returns the personalities of the players of a group.
#


```python 
- getTeamPersonalityDiveristy(personalities: PlayerPersonality[]): decimal
```
### Description
_(auxiliary)_ A method that calculates a diversity value based on a set of personalities.
#
