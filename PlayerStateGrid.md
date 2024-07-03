![PlayerStatesDataFrame](https://github.com/SamGomes/GIMME/wiki/Images/PlayerStatesDataFrame.drawio.png)

This class stores and manages the learning states of a subject. In particular, it uses a [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg) to choose what data to keep/discard when a new state is received. 


### Constructor

```python 
+ PlayerStatesDataFrame(interactionsProfileTemplate: InteractionsProfile,
                        trimAlg: PlayerDataTrimAlg,
                        states: PlayerState[] = []): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| states: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[] | [] | Data structure that stores the past player states. |
| interactionsProfileTemplate: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | The template for creating new interactions profiles. |
| trimAlg: [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg) | - | Reference to an algorithm to trim the entries in ```states```. |
| _(auto,auxiliary)_ flatProfiles: decimal[][] | [] | List of all stored profiles after being flattened. |
| _(auto,auxiliary)_ flatAbilities: decimal[] | [] | List of all stored ability values. |
| _(auto,auxiliary)_ flatEngagements: decimal[] | [] | List of all stored engagement values. |

# Methods

```python 
+ reset(): void
```
### Description
Sets all attributes to their default values.
#

```python 
+ pushToDataFrame(playerState: PlayerState): void
```
### Description
Adds a new ```playerState``` datapoint to the states and updates all auxiliary structures. The states are trimmed using ```trimAlg``` (see above). 
#

```python 
+ getAllStates(): PlayerState[]
```
### Description
Returns all stored datapoints.
#

```python 
+ getAllStatesFlattened(): dict{'profiles':decimal[][],'abilities':decimal[],'engagements':decimal[]}
```
### Description
Returns all stored datapoints as a dictionary containing their flat representations.
#

```python 
+ getNumStates(): int
```
### Description
Returns the number of stored datapoints (length of ```states```).