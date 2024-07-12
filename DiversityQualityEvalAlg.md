![DiversityQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/DiversityQualityEvalAlg.drawio.png)

This class is a child of [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg). It contains the procedure for estimating the quality of a group based on the diversity of its members' estimated preferences. 

# Constructor and Attributes

### Constructor and Members

```python 
DiversityQualityEvalAlg(playerModelBridge: PlayerModelBridge, diversityWeight: decimal): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __diversity_weight: decimal{0..1} | - | An attribute allowing the algorithm to value diversity or alignment. |


# Functions

```python 
get_personalities_list_from_player_ids(group_player_ids: int[]): PlayerPersonality[]
```
### Description
Returns the personalities of the players of a group.
#


```python 
get_team_personality_diveristy(personalities: PlayerPersonality[]): decimal
```
### Description
Calculates a diversity value based on a set of personalities.
#

This class overrides ```evaluate``` (see [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg)). 
