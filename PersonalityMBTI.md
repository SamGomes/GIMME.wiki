![PersonalityMBTI](https://github.com/SamGomes/GIMME/wiki/Images/PersonalityMBTI.drawio.png)

This class extends [PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/PlayerPersonality) based on the way in that the Myers–Briggs Type Indicator (MBTI) models personlaity. The model incorporates a total of 16 possible personality types, measured through four dichotomies: Extraversion or Introversion (E–I), Sensing or Intuition (S–N), Thinking or Feeling (T–F), and Judging or Perceiving (J–P). More information about this model can be consulted [here](https://www.myersbriggs.org/my-mbti-personality-type/the-16-mbti-personality-types/). 


# Constructors and Members

### Constructors

```python 
PersonalityMBTI(): void
PersonalityMBTI(letter1: string, letter2: string, letter3: string, letter4: string): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __letter1: string {E,I} | - | This represents the first MBTI letter. |
| __letter2: string {S,N} | - | This represents the second MBTI letter. |
| __letter3: string {T,F} | - | This represents the third MBTI letter. |
| __letter4: string {J,P} | - | This represents the fourth MBTI letter. |

# Functions

```python 
setLetters(letter1: string, letter2: string, letter3: string, letter4: string): void
```
### Description
Sets the values of each attribute. If the letters are passed in lower case, they are converted to upper case.
#

```python 
get_letters_list(): string[]
```
### Description
Returns a list containing the four MBTI letters.
#

This class overrides ```getPersonalityString```, ```getPairPersonalityDiversity```, and ```getTeamPersonalityDiversity``` (see [PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/PlayerPersonality)): 

```python 
get_personality_string(): string
```
### Description
Returns a string concatenating the four letters, similar to how the profiles are represented in MBTI (e.g., ESTJ).
#

```python 
get_pair_personality_diversity(other: PlayerPersonality): decimal
```
### Description
Considering _n_ diverging letters and ```maxDifferenceValue``` (see [PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/PlayerPersonality)), it returns ```n*(maxDifferenceValue/4)```.
#

```python 
get_team_personality_diversity(players: PlayerPersonality[]): decimal
```
### Description
It calculates a group diversity value using the formula proposed in [this paper](https://dl.acm.org/doi/10.1145/1216262.1216282). The returned value is normalized (see [PlayerPersonality](https://github.com/SamGomes/GIMME/wiki/PlayerPersonality)).