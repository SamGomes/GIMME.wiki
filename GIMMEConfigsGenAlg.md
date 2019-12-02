This class is a child of [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg). It contains the procedure for the formation of group organizations which optimizes the state of the players. The optimization is performed per-iteration and no data is stored among iterations. This entails slower convergence, but is a simple way to assure that re-adaptation to dynamic environments is faster.
Described as the best initial approach to explore. Details can be found in the [scientific paper where the model was defined](https://ieeexplore.ieee.org/abstract/document/8847962).

# Constructor and Attributes

### Constructor

```python 
ConfigsGenAlg(numberOfConfigChoices, minNumberOfPlayersPerGroup, maxNumberOfPlayersPerGroup, preferredNumberOfPlayersPerGroup, fitnessWeights, regAlg)
```

### Attributes
(No additional attributes besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )

# Methods
(No additional methods besides the ones from the base class [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) )