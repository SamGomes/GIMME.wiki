![PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/Images/PlayerModelBridge.png)

The player model bridge connects the execution of the GIMME processes to the player data storage. After creating a child class, a user is required to implement several methods so that the algorithms can fetch the needed data.


# Constructor and Attributes

### Constructor

```python 
PlayerModelBridge()
```

# Methods

```python 
savePlayerState(playerId, newState): void
```
### Description
Called by GIMME whenever a PlayerState needs to be stored in the history of the player with id playerId.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |
| newState: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState) | - | The new player state to store. |

#

```python 
resetPlayer(playerId): void
```
### Description
Called by GIMME whenever a player needs to be reset to original structure values.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#

```python 
getAllPlayerIds(): int[]
```
### Description
Called by GIMME whenever a list of all player ids is needed. Must return an int[]


#

```python 
getPlayerName(playerId): string
```
### Description
Called by GIMME whenever a players' name is needed instead of an id. Must return a string.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#
```python 
getPlayerCurrState(playerId): PlayerState
```
### Description
Called by GIMME whenever the current PlayerState is needed. Must return a PlayerState instance (which can be created from data fetched in the data structure or stored directly).

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#

```python 
getPlayerCurrCharacteristics(playerId): PlayerCharacteristics
```
### Description
Called by GIMME whenever the current PlayerCharacteristics is needed. Must return a PlayerCharacteristics instance (which can be created from data fetched in the data structure or stored directly).

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#

```python 
getPlayerStateGrid(playerId): PlayerStateGrid
```
### Description
Called by GIMME whenever the history of a player is needed. Must return a PlayerStateGrid (which can be created from data fetched in the data structure or stored directly).

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#

```python 
getPlayerPersonality(playerId): InteractionsProfile
```
### Description
Called by GIMME whenever it wants to know the preference a player has for a specific profile. Must return an InteractionsProfile (which can be created from data fetched in the data structure or stored directly).

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |

#

```python 
setPlayerCharacteristics(playerId, characteristics): void
```
### Description
Called by GIMME whenever new values have to be saved for a player's characteristics.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |
| characteristics: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | - | The new characteristics to store. |

# Example

```python


``` 