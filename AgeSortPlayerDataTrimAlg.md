![AgeSortPlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/AgeSortPlayerDataTrimAlg.drawio.png)

This class is a child of [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg), which trims a list of states based on the age of the elements. The older states are discarded. 

# Constructor

```python 
AgeSortPlayerDataTrimAlg(max_num_model_elements: int): void
```

# Functions

```python 
__creation_time_sort(elem: PlayerState): Date
```
### Description
Sorting function to order a list by age.
# 


Overrides ```trimmedList``` (see [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg)).

