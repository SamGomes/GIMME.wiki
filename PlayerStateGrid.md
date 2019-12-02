![PlayerStateGrid](https://github.com/SamGomes/GIMME/wiki/Images/PlayerStateGrid.png)

This class represents the history of a player's learning states. Each data point can be either the player state or the increases observed from a previous state, depending on the implementation. It couples data stored as [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) to current adaptation variables such as the current incentivized profile.


### Constructor

```python 
PlayerStateGrid(numCells=1, maxProfilesPerCell=30,  cells=[[]*numCells]): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| cells: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[][] | [[]*numCells] | Data structure which stores the past player states. Assumes the default value when ommited |
| numCells: int | 1 | The number of cells in the grid. |
| maxProfilesPerCell: int | 30 | The maximum number of stored player states per cell.  |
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
getAllStates(): [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[]
```
### Description
Returns all current stored datapoints.
