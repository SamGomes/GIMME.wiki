![InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/Images/InteractionsProfile.png)

This class adds to the data model of an Interactions Profile some utility methods used to calculate distances. The profile is intended to be normalized before use.


### Constructor

```python 
InteractionsProfile(dimensions: object): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| dimensions: object | {} | The dictionary of dimension keys to values. |


# Methods


# 
```python 
reset(): void
```
### Description
Sets all dimensions to 0.

# 
```python 
init(): void
```
### Description
Resets and normalizes the profile.

# 
```python 
generateCopy(): InteractionsProfile
```
### Description
Returns a copy of the caller.

# 
```python 
normalization(profile: InteractionsProfile): InteractionsProfile
```
### Description
(Auxiliary) returns a normalized copy of profile.

# 
```python 
normalize(): InteractionsProfile
```
### Description
Normalizes the caller and returns it.

# 
```python 
normalized(): InteractionsProfile
```
### Description
Returns a normalized copy of the caller.




# 
```python 
randomization(profile: InteractionsProfile): InteractionsProfile
```
### Description
(Auxiliary) returns a randomized copy of profile.

# 
```python 
randomize(): InteractionsProfile
```
### Description
Randomizes the caller and returns it.

# 
```python 
randomized(): InteractionsProfile
```
### Description
Returns a randomized copy of the caller.





```python 
distanceBetween(profileToTest: InteractionsProfile): float
```
### Description
Calculates the euclidean distance between this and other profile.

#
```python 
sqrDistanceBetween(profileToTest: InteractionsProfile): float
```
### Description
Calculates the squared euclidean distance between this and other profile.

