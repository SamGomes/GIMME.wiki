![ProximitySortPlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/ProximitySortPlayerDataTrimAlg.drawio.png)

This class is a child of [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg), which trims a list of states based on the age and proximity of the elements. The older states are discarded, and if there are close points they are also discarded to avoid redundancy and increase exploration. It also supports that the residue between two phases is discarded first (this is informed by the ```stateType``` in each [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)). GIMME can benefit from the latter when bootstrapping the system because simulated data needs to be discarded as real data is added.


# Constructor and Members

### Constructor

```python 
ProximitySortPlayerDataTrimAlg(max_num_model_elements: int, epsilon: decimal = 0.01, acc_state_residue: bool =  False): void
```

### Members
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __epsilon: decimal | 0.01 | A limit to the distance considered to be close. |
| __acc_state_residue: boolean | False | Informs the algorithm if it should consider ```stateType``` (see above). |


# Functions

```python 
consider_state_residue(acc_state_residue: boolean): void
```
### Description
Sets the `__acc_state_residue` flag.
# 

```python 
__proximity_sort(elem: PlayerState): decimal
```
### Description
Sorting function to order a list by proximity.
# 

```python 
__creation_time_sort(elem: PlayerState): decimal
```
### Description
Sorting function to order a list by age.
# 

Overrides ```trimmedList``` (see [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg)).