![SynergiesTabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/SynergiesTabQualityEvalAlg.drawio.png)

This class is a child of [TabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/TabQualityEvalAlg). It contains the procedure for the estimation of new states using a matrix of preference synergies. This matrix informs how well learners endowed with different preferences can work together. 

# Constructor and Attributes

### Constructor

```python 
+ SynergiesTabQualityEvalAlg(playerModelBridge: PlayerModelBridge, 
                             taskModelBridge: TaskModelBridge, 
                             synergyTablePath: string): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| taskModelBridge: TaskModelBridge | - | The connector for the task data storage. |
| synergyMatrix: decimal[][] | - | The value matrix. |
| synergyTablePath: string | - | The path to fetch the value matrix. |


# Methods

```python 
- symmetrize(table: decimal[][]): decimal[][] 
```
### Description
This method allows to build the rest of the matrix as symmetric if only one diagonal is defined.
#

```python 
- predictTasks(taskId: int, playerId: int): int {future feature}
```
### Description
_(future feature)_ This method allows to recover a task from a task attribution matrix (currently it is not used). 
# 

This class overrides ```predict(profile: InteractionsProfile, playerId: int)``` (see [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg)). 

