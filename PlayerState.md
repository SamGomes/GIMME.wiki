![PlayerState](https://github.com/SamGomes/GIMME/wiki/Images/PlayerState.png)

This class represents the learning state of a player. It couples data stored in PlayerCharacteristics to current adaptation variables such as the current incentivized profile.


### Constructor

```python 
PlayerState(creationTime: int, profile: InteractionsProfile, characteristics: PlayerCharacteristics, dist: int): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| creationTime: Time | current time | Timestep representing the time when the instance was created. |
| profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | 0.0 | The current incentivized profile. |
| characteristics: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | 0.0 | The current characteristics of the player.  |
| dist: float | 0.0 | Used as an auxiliary variable to store the distance between other profiled PlayerState. |


# Methods

```python 
distanceBetween(profileToTest): float
```
### Description
Calculates the euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |

#
```python 
sqrDistanceBetween(profileToTest): float
```
### Description
Calculates the squared euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |


#
```python 
normalizedDistanceBetween(profileToTest): float
```
### Description
Calculates the normalized euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |

#

```python 
reset(): void
```
### Description
Sets all characteristics to the default values.
