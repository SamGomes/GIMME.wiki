![QualitySortPlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/QualitySortPlayerDataTrimAlg.drawio.png)

This class is a child of [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg) that trims a list of player states based on their expressed performance. It supports a mixed age-quality approach where the residue between two phases is discarded first (this approach is informed by the ```stateType``` in [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)). GIMME can benefit from this mixed approach when bootstrapping the system, because simulated data needs to be discarded as real data is added.


# Constructor and Members

### Constructor

```python 
QualitySortGridTrimAlg(max_num_model_elements: int, quality_weights: PlayerCharacteristics = {ability = 0.5, engagement = 0.5}, acc_state_residue: boolean =  False): void
```

### Members
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __quality_weights: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | {ability = 0.5, engagement = 0.5} | These characteristics are used when calculating a state quality. |
| __acc_state_residue: boolean | False | Informs the algorithm if it should consider ```stateType``` (see above). |


# Functions

```python 
consider_state_residue(acc_state_residue: boolean): void
```
### Description
Sets the `__acc_state_residue` flag.
# 


```python 
__state_type_filter(elem: PlayerState): boolean
```
### Description
Compares states to find if they are real or computed as part of a bootstrap process (see [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)).
# 


```python 
__calc_quality(state: PlayerState): decimal
```
### Description
Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 

```python 
__q_sort(elem: PlayerState): decimal
```
### Description
Compares states to sort a list by quality.
# 

```python 
__calc_quality(state: PlayerState): decimal
```
### Description
Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 


Overrides ```trimmedList``` (see [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg)).

