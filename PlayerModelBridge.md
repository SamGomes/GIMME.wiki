![PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/Images/PlayerModelBridge.png)

The player model bridge connects the execution of the GIMME processes to the player data storage. After creating a child class, a user is required to implement several methods so that the algorithms can fetch the needed data.


# Constructor and Attributes

### Constructor

```python 
PlayerModelBridge()
```

# Methods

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
setPlayerCharacteristics(playerId, characteristics): void
```
### Description
Called by GIMME whenever new values have to be saved for a player's characteristics.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |
| characteristics: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | - | The new characteristics to store. |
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
setPlayerPersonality(playerId, personality): void
```
### Description
Called to save the preference a player has for a specific profile.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. 
| personality: PlayerCharacteristics | - | The preference to save. |

#


```python 
setPlayerCharacteristics(playerId, characteristics): void
```
### Description
Called to set the characteristics of a player without saving in the history.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. 
| characteristics: PlayerCharacteristics | - | The characteristics to save. |

#


```python 
setPlayerProfile(playerId, profile): void
```
### Description
Called to set the profile of a player without saving in the history.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. 
| profile: InteractionsProfile | - | The profile to save. |

#


```python 
setAndSavePlayerStateToGrid(playerId, increases, newState): void
```
### Description
Called by GIMME whenever a PlayerState needs to be stored in the history of the player with id playerId.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the player to consider. |
| increases: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | - | [for efficiency] Increases from last state. |
| newState: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState) | - | The new player state to store. |

#




# Example

```python

#custom player bridge which adds other auxiliary methods to the interface methods
class CustomPlayerModelBridge(PlayerModelBridge):
	def __init__(self, players):
		self.players = players
		self.numPlayers = len(players)


	def registerNewPlayer(self, playerId, name, currState, pastModelIncreasesGrid, currModelIncreases, personality):
		self.players[int(playerId)] = PlayerModelMock(playerId, name, currState, pastModelIncreasesGrid, currModelIncreases, personality)	
	def resetPlayer(self, playerId):
		self.players[int(playerId)].currState.reset()
	def updatePlayerState(self, playerId, newState):
		self.players[int(playerId)].currState = newState
	def savePlayerState(self, playerId, increases, newState):
		self.players[int(playerId)].currState = newState
		self.players[int(playerId)].pastModelIncreasesGrid.pushToGrid(increases)

	def setBaseLearningRate(self, playerId, blr):
		self.players[int(playerId)].baseLearningRate = blr
	def getBaseLearningRate(self, playerId):
		return self.players[int(playerId)].baseLearningRate

	def getAllPlayerIds(self):
		return [int(i) for i in range(self.numPlayers)]

	def getPlayerName(self, playerId):
		return self.players[int(playerId)].name
	def getPlayerCurrState(self,  playerId):
		return self.players[int(playerId)].currState
	def getPlayerCurrProfile(self,  playerId):
		return self.players[int(playerId)].currState.profile
	def getPlayerStateGrid(self, playerId):
		return self.players[int(playerId)].pastModelIncreasesGrid
	def getPlayerCurrCharacteristics(self, playerId):
		return self.players[int(playerId)].currState.characteristics
	def getPlayerPersonality(self, playerId):
		return self.players[int(playerId)].personality

	def setPlayerPersonality(self, playerId, personality):
		self.players[int(playerId)].personality = personality
	def setPlayerCharacteristics(self, playerId, characteristics):
		self.players[int(playerId)].currState.characteristics = characteristics




``` 