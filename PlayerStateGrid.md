![PlayerStateGrid](https://github.com/SamGomes/GIMME/wiki/Images/PlayerStateGrid.png)

This class represents the history of a player's learning states. Each data point can be either the player state or the increases observed from a previous state, depending on the implementation. It couples data stored as [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) to current adaptation variables such as the current incentivized profile.


### Constructor

```python 
PlayerStateGrid(interactionsProfileTemplate: InteractionsProfile, gridTrimAlg: GridTrimAlg): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| cells: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[][] | - | Data structure which stores the past player states. |
| interactionsProfileTemplate: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | The template for creating new interactions profiles. |
| gridTrimAlg: [GridTrimAlg](https://github.com/SamGomes/GIMME/wiki/GridTrimAlg) | - | Reference to an algorithm to trim the profiles in the grid. |
| dimSpan: int | - | The dimensions needed to store the cells. |
| numCells: int | 1 | The number of cells in the grid. |
| serializedCells: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[] | [] | Data structure which stores all of the past player states. Its use is internal and for better efficiency when calling getAllStates. |

# Methods

```python 
reset(): void
```
### Description
Sets all characteristics to the default values.

#

```python 
pushToGrid(playerState: PlayerState): void
```
### Description
Adds a new datapoint to the player grid.


|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerState: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState) | - | The datapoint to add to the grid. |

#

```python 
getAllStates(): PlayerState[]
```
### Description
Returns all current stored datapoints.
