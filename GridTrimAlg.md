![GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/GridTrimAlg.png)

GridTrimAlg is an abstract base class for the algorithms responsible for trimming the cells of a [PlayerStateGrid](). The algorithm uses the method ```trimmedList''' for this purpose.


# Constructor and Attributes

### Constructor

```python 
GridTrimAlg(): void
```

# Methods

```python 
trimmedList(pastModelIncs: PlayerState[]): PlayerState[]
```
### Description
Actually trims the list of player states passed as input and returns the trimmed result list.
