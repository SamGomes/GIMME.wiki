![PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/Images/PlayerModelBridge.drawio.png)

The player model bridge connects the execution of the GIMME processes to the player data storage. After creating a child class, a user is required to implement several methods so that the algorithms of the framework can fetch and save data.


# Constructor and Attributes

### Constructor

```python 
+ PlayerModelBridge(): void
```

# Methods
```python 
+ resetPlayer(playerId: int): void
```
### Description
A method called whenever a learner needs to be reset to original structure values.
#

```python 
+ getAllPlayerIds(): int[]
```
### Description
A method called whenever a list of all learner ids is needed. Must return an int[]
#

```python 
+ getPlayerName(playerId: int): string
```
### Description
A method called whenever a learner's name is needed instead of an id. Must return a string.
#

```python 
+ getPlayerCurrState(playerId: int): PlayerState
```
### Description
A method called whenever the latest PlayerState of a learner is needed. Must return a PlayerState instance (which can be created from data fetched in the data structure or stored directly). 
#

```python 
+ getPlayerCurrCharacteristics(playerId: int): PlayerCharacteristics
```
### Description
A method called whenever the current PlayerCharacteristics is needed. Must return a PlayerCharacteristics instance (which can be created from data fetched in the data structure or stored directly).
#

```python 
+ getPlayerStatesDataFrame(playerId: int): PlayerStatesDataFrame
```
### Description
A method called whenever the history of a player is needed. Must return a PlayerStatesDataFrame (which can be created from data fetched in the data structure or stored directly).
#


```python 
+ getPlayerPreferencesEst(playerId: int): InteractionsProfile
```
### Description
A method called whenever the estimated preference of a player is needed. Must return an InteractionsProfile (which can be created from data fetched in the data structure or stored directly).
#


```python 
+ setAndSavePlayerStateToDataFrame(playerId: int, increases: PlayerCharacteristics, newState: PlayerState): void
```
### Description
A method called to update and save a PlayerState to the storage entry of a player.
#


```python 
+ setPlayerPreferencesEst(playerId: int, preferences: InteractionsProfile): void
```
### Description
A method called to save an estimation of the preference profile of a player.
#


```python 
+ setPlayerCharacteristics(playerId: int, characteristics: PlayerCharacteristics): void
```
### Description
A method called to set the PlayerCharacteristics of a player.
#


```python 
+ setPlayerProfile(playerId: int, profile: InteractionsProfile): void
```
### Description
A method called to set the current profile of a player.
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
	def setAndSavePlayerStateToGrid(self, playerId, increases, newState):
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
	def setPlayerProfile(self, playerId, profile):
		self.players[int(playerId)].currState.profile = profile




``` 