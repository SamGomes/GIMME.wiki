![InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/Images/InteractionsProfile.png)

This class adds to the data model of an Interactions Profile some utility methods used to calculate distances.


### Constructor

```python 
InteractionsProfile(K_i, K_cp, K_mh, K_pa): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| K_i: float | 0.0 | The "individual" dimension. Ranges between 0.0 and 1.0. |
| K_cp: float | 0.0 | The "competition" dimension. Ranges between 0.0 and 1.0. |
| K_mh: float | 0.0 | The "mutual help" dimension. Ranges between 0.0 and 1.0. |
| K_pa: float | 0.0 | The "psychic altruistic" dimension. Ranges between 0.0 and 1.0. |


# Methods

```python 
distanceBetween(profileToTest): float
```
### Description
Calculates the euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |

#
```python 
sqrDistanceBetween(profileToTest): float
```
### Description
Calculates the squared euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |


#
```python 
normalizedDistanceBetween(profileToTest): float
```
### Description
Calculates the normalized euclidean distance between this and other profile.

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| profileToTest: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | -| The other profile to compare |


# 
```python 
reset(): void
```
### Description
Sets all characteristics to the default values.
