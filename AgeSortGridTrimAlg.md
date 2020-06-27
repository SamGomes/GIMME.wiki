![GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/GridTrimAlg.png)

This class is a child of [GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/GridTrimAlg), which trims a cell based on the age of player states. The older states are discarded. 

# Constructor and Attributes

### Constructor

```python 
AgeSortGridTrimAlg(maxNumModelElements: int): void
```
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| maxNumModelElements: int | 30 | The maximum number of stored states in the trimmed list. |


(No more additional attributes besides the ones from the base class [GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/GridTrimAlg) )




# Methods

```python 
creationTimeSort(elem)
```
### Description
(Auxiliary) comparer to sort a list by age.
# 


# Method Overrides

```python 
 trimmedList(pastModelIncs: PlayerState[]): PlayerState[]
```

