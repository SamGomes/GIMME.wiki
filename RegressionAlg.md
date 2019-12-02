![RegressionAlg](https://github.com/SamGomes/GIMME/wiki/Images/RegressionAlg.png)

RegressionAlg is an abstract base class for the regression algorithms. These algorithms can be called to make predictions about players' next states while performing some of the group organization algorithms. Currently, GIMME implements only KNN for regression. However, this is open to extension by using Neural Networks, Reinforcement Learning, etc...


# Constructor and Attributes

### Constructor

```python 
RegressionAlg(playerModelBridge: PlayerModelBridge)
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |


# Methods

```python 
predict(profile: InteractionsProfile, playerId: int): void
```
### Description
Actually predicts a state for a player when facing a profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The profile for which to estimate a player state |
| playerId: int | -| The id of the player for which to estimate a player state |


# Example

```python
regressionAlg = KNNRegression(playerBridge, 5)
print(regressionAlg.predict(InteractionsProfile(0.2,0.5,0.6,0.2), 5))
#return: <PlayerStructs.PlayerState object at 0x7fe5452a0b10>
```