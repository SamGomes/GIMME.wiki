![AgeSortPlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/AgeSortPlayerDataTrimAlg.drawio.png)

This class is a child of [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg), which trims a list of states based on the age of the elements. The older states are discarded. 

# Constructor and Attributes

### Constructor

```python 
+ AgeSortPlayerDataTrimAlg(maxNumModelElements: int): void
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| maxNumModelElements: int | - | The maximum number of states in the trimmed list. |


# Methods

```python 
- creationTimeSort(elem: PlayerState): Date
```
### Description
(auxiliary) Comparer to sort a list by age.
# 


Overrides ```trimmedList(pastModelIncs: PlayerState[]): PlayerState[]``` (see [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg)).

