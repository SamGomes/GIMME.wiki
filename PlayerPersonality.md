![PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/Images/PlayerPersonality.drawio.png)

Abstract class that represents the inherent preference of a subject through their personality. Different personality models can be implemented as subclasses. 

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
_(virtual)_ + getPersonalityString(): string
```
### Description
It returns a textual representation of the personality profile.
#

```python 
_(virtual)_ + getPairPersonalityDiversity(other: PlayerPersonality): decimal
```
### Description
It determines the difference between two personality profiles. In the concrete implementations, ```other``` type should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
#

```python 
_(virtual)_ + getTeamPersonalityDiversity(players: PlayerPersonality[]): decimal
```
### Description
It calculates a group diversity value. In the concrete implementations, the type of each member of ```players``` should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
