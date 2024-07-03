![PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/Images/PlayerPersonality.drawio.png)

PlayerPersonality is an abstract class that represents the inherent preference of a subject through their personality. Different personality models can be implemented as subclasses. 

### Constructor

```python 
+ PlayerPersonality(): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| _(auto,auxiliary)_ maxDifferenceValue: decimal | 1.0 | Used if the distance between personality profiles is needed. The maximum difference value between two personalities. |

# Methods

```python 
+ getPersonalityString(): string
```
### Description
_(abstract)_ It returns a textual representation of the personality profile.
#

```python 
+ getPairPersonalityDiversity(other: PlayerPersonality): decimal
```
### Description
_(abstract)_ It determines the difference between two personality profiles. In the concrete implementations, ```other``` type should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
#

```python 
+ getTeamPersonalityDiversity(players: PlayerPersonality[]): decimal
```
### Description
_(abstract)_ It calculates a group diversity value. In the concrete implementations, the type of each member of ```players``` should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
