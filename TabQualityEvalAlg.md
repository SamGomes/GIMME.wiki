![TabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/TabQualityEvalAlg.drawio.png)

This class is a child of [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg) and abstracts regression-based quality evaluation of a group. This implies using a regression method to infer a new learner state from a given interactions profile and evaluating the quality of that state.

# Constructor and Attributes

### Constructor

```python 
+ TabQualityEvalAlg(playerModelBridge: PlayerModelBridge): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerPrefEstimates: InteractionsProfile[] | {} | Container for all learners' preference estimations (that are updated using a [PreferencesEstAlg](https://github.com/SamGomes/GIMME/wiki/PreferencesEstAlg)). |

# Methods
```python 
# getPlayerPreferencesEstimations(): InteractionsProfile[]
```
### Description
This method returns all learners' estimated preferences. 
# 

This class overrides ```isTabular()```. For this algorithm, ```isTabular()``` method returns ```True```.