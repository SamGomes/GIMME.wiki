![PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/PlayerDataTrimAlg.drawio.png)

PlayerDataTrimAlg is an abstract base class for the algorithms responsible for managing the states (datapoints) of a [PlayerStatesDataFrame](https://github.com/SamGomes/GIMME/wiki/PlayerStatesDataFrame). The class uses the function ```trimmedList``` for this purpose.


# Constructor and Member

### Constructor
```python 
PlayerDataTrimAlg(max_num_model_elements: int): void
```

### Member
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| _max_num_model_elements: int | - | The number of states (datapoints) to keep after trimming de player history. |


# Function
```python 
trimmed_list(past_model_incs: PlayerState[]): PlayerState[][] {abstract}
```
### Description
_(abstract)_ Trims the list of player states passed as input and returns a list containing the updated ```pastModelIncs``` in the first position and the removed element(s) in the second position.
