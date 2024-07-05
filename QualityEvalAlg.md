![QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/QualityEvalAlg.drawio.png)

QualityEvalAlg is an abstract base class for the algorithms that evaluate the quality of a group while group formation is performed. Currently, three types of algorithm is supported: group-prediction approaches evaluate the group as a whole (only [DiversityQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/GroupQualityEvalAlg) is implemented); regression approaches that compute a new learner state based on a profile and derive the quality of the profile for the learner ([RegQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/RegQualityEvalAlg)); and tabular approaches that predict the quality of a profile to a learner based on a profile value table ([TabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/TabQualityEvalAlg)). 

_Note: this class was previously called RegressionAlg and some code versions still consider this name. Besides, consider that it will still suffer deeper refactoring._

# Constructor and Attributes

### Constructor

```python 
+ QualityEvalAlg(playerModelBridge: PlayerModelBridge): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the player data storage. |


# Methods

```python 
+ isTabular(): bool
```
### Description
A method that informs if the current QualityEvalAlg is tabular.
#

```python 
+ isGroupPredict(): bool
```
### Description
A method that informs if the current QualityEvalAlg is based on group evaluation. 
#

```python 
+ predict(profile: InteractionsProfile, playerId: int): decimal
```
### Description
_(abstract)_ A method that returns a quality of a interactions profile for a given learner.
#


```python 
+ groupPredict(groupIds: int[]): decimal
```
### Description
_(abstract)_ A method that returns a quality of a group containing the players with ids in ```groupIds```.
#


```python 
+ getCompPercentage(): decimal
```
### Description
_(auxiliary)_ A method that returns the completion percentage of a quality evaluation procedure.
#

# Example

```python
regressionAlg = KNNRegression(playerBridge, 5)
print(regressionAlg.predict(InteractionsProfile(0.2,0.5,0.6,0.2), 5))
#return: <PlayerStructs.PlayerState object at 0x7fe5452a0b10>
```