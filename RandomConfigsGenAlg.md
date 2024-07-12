![RandomConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/RandomConfigsGenAlg.drawio.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains the procedure for the formation of random group organizations. No optimization technique is used. Just uniformly distributed randomness...

# Constructor and Attributes

### Constructor
```python 
RandomConfigsGenAlg(player_model_bridge: PlayerModelBridge,
        interactions_profile_template: InteractionsProfile,
        preferred_num_players_per_group: int = None,
        min_num_players_per_group: int = 2,
        max_num_players_per_group: int = 5,
        joint_player_constraints: string = "",
        separated_player_constraints: string = "")
```

# Methods
Overrides ```organize()``` (see [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg)).
