![RandomConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/Images/RandomConfigsGenAlg.png)

This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains the procedure for the formation of random group organizations. No optimization technique is used. Just uniformly distributed randomness...

# Constructor and Attributes

### Constructor
```python 
RandomConfigsGenAlg(playerModelBridge: PlayerModelBridge,
        interactionsProfileTemplate: InteractionsProfile,
        preferredNumberOfPlayersPerGroup: int,
        minNumberOfPlayersPerGroup: int,
        maxNumberOfPlayersPerGroup: int,
        jointPlayerConstraints: string = "",
        separatedPlayerConstraints: string = "")
```

### Attributes
(No additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )

# Methods
Overrides ```organize(): dict { groups: int[][], profiles: InteractionsProfile[], avgCharacteristics: PlayerCharacteristics[], tasks: int[] }```.
