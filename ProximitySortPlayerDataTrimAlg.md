![ProximitySortPlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/ProximitySortPlayerDataTrimAlg.drawio.png)

This class is a child of [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg), which trims a list of states based on the age and proximity of the elements. The older states are discarded, and if there are close points they are also discarded to avoid redundancy and increase exploration. It also supports that the residue between two phases is discarded first (this is informed by the ```stateType``` in each [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)). GIMME can benefit from the latter when bootstrapping the system because simulated data needs to be discarded as real data is added.


# Constructor and Attributes

### Constructor

```python 
+ ProximitySortPlayerDataTrimAlg(maxNumModelElements: int, epsilon: decimal = 0.01, accStateResidue: bool =  False): void
```

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| maxNumModelElements: int | - | The maximum number of states in the trimmed list. |
| epsilon: decimal | 0.01 | A limit to the distance considered to be close. |
| accStateResidue: bool | False | Informs the algorithm if it should consider ```stateType``` (see above). |


# Methods

```python 
+ considerStateResidue(accStateResidue: bool): void
```
### Description
Sets the `accStateResidue` flag.
# 

```python 
- proximitySort(elem: PlayerState): decimal
```
### Description
Comparer to sort a list by proximity.
# 

```python 
- creationTimeSort(elem: PlayerState): decimal
```
### Description
Comparer to sort a list by age.
# 

Overrides ```trimmedList(pastModelIncs: PlayerState[]): PlayerState[]``` (see [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg)).