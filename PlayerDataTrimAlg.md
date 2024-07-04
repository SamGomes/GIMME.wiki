![PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/Images/PlayerDataTrimAlg.drawio.png)

PlayerDataTrimAlg is an abstract base class for the algorithms responsible for managing the states (datapoints) of a [PlayerStatesDataFrame](https://github.com/SamGomes/GIMME/wiki/PlayerStatesDataFrame). The algorithm uses the method ```trimmedList''' for this purpose.


# Constructor

```python 
+ PlayerDataTrimAlg(): void
```

# Methods

```python 
+ trimmedList(pastModelIncs: PlayerState[]): PlayerState[][]
```
### Description
_(abstract)_ Trims the list of player states passed as input and returns a list containing the updated ```pastModelIncs``` in the first position and the removed element(s) in the second position.
