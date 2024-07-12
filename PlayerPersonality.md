![PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/Images/PlayerPersonality.drawio.png)

PlayerPersonality is an abstract class that represents the inherent preference of a subject through their personality. Different personality models can be implemented as subclasses. 

# Constructor and Members

### Constructor

```python 
PlayerPersonality(): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| _(auto,auxiliary)_ _max_difference_value: decimal | 1.0 | Used if the distance between personality profiles is needed. The maximum difference value between two personalities. |

# Functions

```python 
get_personality_string(): string {abstract}
```
### Description
_(abstract)_ Returns a textual representation of the personality profile.
#

```python 
get_pair_personality_diversity(other: PlayerPersonality): decimal {abstract}
```
### Description
_(abstract)_ Determines the difference between two personality profiles. In the concrete implementations, ```other``` type should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
#

```python 
get_team_personality_diversity(players: PlayerPersonality[]): decimal {abstract}
```
### Description
_(abstract)_ Calculates a group diversity value. In the concrete implementations, the type of each member of ```players``` should match the caller and the returned value should be normalized: from 0 (no difference) to 1 (max difference).
