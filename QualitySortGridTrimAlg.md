![GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/GridTrimAlg.png)

This class is a child of [GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/GridTrimAlg), which trims a cell based on the quality of player states. The older states are discarded. It also supports a mixed age-quality approach, where the residue between two phases is discarded first. GIMME can benefit from this mixed approach when bootstrap data needs to be discarded without totally discarding quality sort.

# Constructor and Attributes

### Constructor

```python 
QualitySortGridTrimAlg(maxNumModelElements: int, qualityWeights: PlayerCharacteristics(ability = 0.5, engagement = 0.5)), accStateResidue: bool =  False): void
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| qualityWeights: PlayerCharacteristics | PlayerCharacteristics(ability = 0.5, engagement = 0.5)) | These characteristics are used when calculating a state quality. |
| accStateResidue | False | Informs the algorithm if what is stored currently is considered residue. |

(No more additional attributes besides the ones from the base class [GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/GridTrimAlg) )




# Methods

```python 
qSort(elem)
```
### Description
(Auxiliary) comparer to sort a list by quality.
# 

```python 
calcQuality(state: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)): float
```
### Description
(Auxiliary) Computes the quality of a player state, between 0 and 1. A higher value means better quality.
# 

```python 
 considerStateResidue(accStateResidue: bool): void
```
### Description
Sets the `accStateResidue` flag.
# 

# Method Overrides

```python 
 trimmedList(pastModelIncs: PlayerState[]): PlayerState[]
```

