![SynergiesTabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/Images/SynergiesTabQualityEvalAlg.drawio.png)

This class is a child of [TabQualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/TabQualityEvalAlg). It contains the procedure for the estimation of new states using a matrix of preference synergies. This matrix informs how well learners endowed with different preferences can work together. 

# Constructor and Attributes

### Constructor

```python 
SynergiesTabQualityEvalAlg(player_model_bridge: PlayerModelBridge,
                           synergy_table_path: string): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __synergy_matrix: decimal[][] | - | The value matrix. |


# Methods

```python 
__symmetrize(table: decimal[][]): decimal[][] 
```
### Description
This method allows to build the rest of the matrix as symmetric if only one diagonal is defined.
#

This class overrides ```evaluate``` (see [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg)). 

