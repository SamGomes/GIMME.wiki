![PlayerStatesDataFrame](https://github.com/SamGomes/GIMME/wiki/Images/PlayerStatesDataFrame.drawio.png)

This class stores and manages the learning states of a subject. In particular, it uses a [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg) to choose what data to keep/discard when a new state is received. 


# Constructor and Members

### Constructor

```python 
PlayerStatesDataFrame(interactions_profile_template: InteractionsProfile,
                        trim_alg: PlayerDataTrimAlg,
                        states: PlayerState[] = []): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| states: [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState)[] | [] | Data structure that stores the past player states. |
| interactions_profile_template: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - | The template for creating interactions profiles. |
| trim_alg: [PlayerDataTrimAlg](https://github.com/SamGomes/GIMME/wiki/PlayerDataTrimAlg) | - | Reference to an algorithm to trim the entries in ```states```. |
| _(auto,auxiliary)_ flat_profiles: decimal[][] | [] | List of all stored profiles after being flattened. |
| _(auto,auxiliary)_ flat_abilities: decimal[] | [] | List of all stored ability values. |
| _(auto,auxiliary)_ flat_engagements: decimal[] | [] | List of all stored engagement values. |

# Functions

```python 
reset(): void
```
### Description
Sets all attributes to their default values.
#

```python 
push_to_data_frame(player_state: PlayerState): void
```
### Description
Adds a new ```playerState``` datapoint to the states and updates all auxiliary structures. The states are trimmed using ```trimAlg``` (see above). 
#

```python 
get_all_states(): PlayerState[]
```
### Description
Returns all stored datapoints.
#

```python 
get_all_states_flatten(): dict{'profiles':decimal[][],'abilities':decimal[],'engagements':decimal[]}
```
### Description
Returns all stored datapoints as a dictionary containing their flat representations.
#

```python 
get_num_states(): int
```
### Description
Returns the number of stored datapoints (length of ```states```).