![PlayerState](https://github.com/SamGomes/GIMME/wiki/Images/PlayerState.drawio.png)

This class represents the learning state of a subject. It couples data stored in [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) to other dynamic adaptation variables, such as the current incentivized profile.

### Constructor

```python 
+ PlayerState(stateType: int = 1, 
              profile: InteractionsProfile = InteractionsProfile(), 
              characteristics: PlayerCharacteristics = PlayerCharacteristics(), 
              dist: decimal = -1, 
              quality: decimal = -1,
              group: int[] = [],
              tasks: int[] = []): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| _(auto)_ creationTime: Time | current time | The time when the instance was created. |
| stateType: int* | 1 | Informs if this state corresponds to a simulated state or a real state. |
| profile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | InteractionsProfile() | The [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) that was being promoted in the creation of this instance. |
| characteristics: [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) | PlayerCharacteristics() | The characteristics of the player at the time that this instance was created.  |
| _(auxiliary)_ dist: decimal | -1.0 | Used to store the distance between other profiled PlayerState. |
| _(auxiliary)_ quality: decimal | -1.0 | Used to store the quality of the state as measured by a [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg). |
| _(auxiliary)_ group: int[] | [] | Used to store the learner's group at the instance creation time. |
| _(auxiliary)_ tasks: int[] | [] | Used to store the learner's assigned tasks at the instance creation time. |

_*Although stateType is an integer and can be extended to include other categories, it is treated as a boolean, having two values {0:Simulated, 1:Real}._    

# Methods

```python 
+ reset(): PlayerState
```
### Description
It sets all attributes to their default values and then returns the updated caller instance.
