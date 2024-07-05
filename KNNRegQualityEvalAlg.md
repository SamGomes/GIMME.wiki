![KNNRegQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/KNNRegQualityEvalAlg.drawio.png)

This class is a child of [RegQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/RegQualityEvalAlg). It contains the procedure for the estimation of new states using the algorithm [K-Nearest Neighbors for Regression](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm).

# Constructor and Attributes

### Constructor

```python 
+ KNNRegQualityEvalAlg(playerModelBridge: PlayerModelBridge, 
                       numberOfNNs: int, 
                       qualityWeights: PlayerCharacteristics = {ability = 0.5, engagement = 0.5}): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| numberOfNNs: int | - | The number of nearest neighbors when executing KNN. |


# Methods

```python 
- calcQuality(state: PlayerState): decimal
```
### Description
Computes the quality of a player state, between 0 and 1. A higher value means better quality.
#

```python 
- distSort(elem: PlayerState): decimal
```
### Description
Comparer to sort a list by the Euclidean distance between the profiles of player states.
# 

This class overrides ```predict(profile: InteractionsProfile, playerId: int)``` (see [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg)). 

