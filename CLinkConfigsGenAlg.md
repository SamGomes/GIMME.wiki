![CLinkConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/CLinkConfigsGenAlg.drawio.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains a group formation procedure inspired by the C-Link algorithm (see this [paper](https://www.sciencedirect.com/science/article/abs/pii/S0952197616302536) for more information about C-Link), an heuristic algorithm based on data clustering. 

_Even though our implementation is optimized via a binary representation and a C++ solver, we suspended our support for this approach and so it is recommended to apply the other [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) sub-classes._


# Constructor and Members

### Constructor

```python 
CLinkConfigsGenAlg(
        player_model_bridge: PlayerModelBridge,        
        interactions_profile_template: InteractionsProfile,         
        quality_eval_alg: QualityEvalAlg,
        pers_est_alg: PersonalityEstAlg,
        preferred_num_players_per_group: int = None,
        min_num_players_per_group: int = 2,
        max_num_players_per_group: int = 5,
        joint_player_constraints: string = "",
        separated_player_constraints: string = ""): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| __quality_eval_alg: [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg) | - | The algorithm to be used for evaluating the quality of a group configuration. |
| __pref_est_alg: [PreferencesEstAlg](https://github.com/SamGomes/GIMME/wiki/PreferencesEstAlg) | - | The algorithm used to build players' preference estimates |
| __coalitions_profiles: decimal[][] | - | The [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) of each group, stored in their flat representations. |
| __coalitions_avg_characteristics: decimal[][] | - | The [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics) of each group, stored in their flat representations. |
| __coalitions_values: decimal[] | - | The computed qualities of each group, updated before group formation in each ```organize``` call. |

# Functions


```python 
__compute_all_coalitions_values(): decimal[]
```
### Description
Returns all group quality values, resorting to the [QualityEvalAlg](https://github.com/SamGomes/GIMME/wiki/QualityEvalAlg) passed as a parameter.
#

Overrides ```organize()``` (see [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg)).