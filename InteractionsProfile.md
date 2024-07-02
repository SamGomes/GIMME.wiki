![InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/Images/InteractionsProfile.drawio.png)

This class defines an interaction preference profile. It includes some methods that can be used to transform and manipulate the profile.


### Constructor

```python 
+ InteractionsProfile(dimensions: dict): void
```

### Attributes

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| dimensions: dict | {} | The dictionary of dimension keys to values. |
| dimensionality: int | {} | The number of dimensions of the profile. |


# Methods


# 
```python 
+ reset(): void
```
### Description
Sets all dimensions to 0.
# 

```python 
+ init(): void
```
### Description
Resets and normalizes the profile.
# 

```python 
+ generateCopy(): InteractionsProfile
```
### Description
Returns a copy of the caller.
# 

```python 
- normalization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ Returns a normalized copy of a given profile.
# 

```python 
+ normalize(): InteractionsProfile
```
### Description
Normalizes the caller and returns it.
# 

```python 
+ normalized(): InteractionsProfile
```
### Description
Returns a normalized copy of the caller.




# 
```python 
- randomization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ Returns a randomized copy of profile.

# 
```python 
+ randomize(): InteractionsProfile
```
### Description
Randomizes the caller and returns it.

# 
```python 
+ randomized(): InteractionsProfile
```
### Description
Returns a randomized copy of the caller.
#




```python 
+ distanceBetween(profileToTest: InteractionsProfile): float
```
### Description
Calculates the euclidean distance between this and other profile.
#

```python 
+ sqrDistanceBetween(profileToTest: InteractionsProfile): float
```
### Description
Calculates the squared euclidean distance between this and other profile.
#


```python 
+ flattened(): object[]
```
### Description
Returns an array with the values of the ```dimensions``` of the caller.
#


```python 
+ unflatten(array: object[]): InteractionsProfile
```
### Description
Assigns ```dimensions``` values of the caller as the elements of a given array in the same order. Returns the updated caller. 
#


```python 
+ unflattened(array: object[]): InteractionsProfile
```
### Description
Assigns ```dimensions``` values as the elements of a given array in the same order. Returns a copy of the caller. 
#


```python 
- unflattenFunc(profile: InteractionsProfile, array: object[]): InteractionsProfile
```
### Description
_(auxiliary)_  Assigns ```dimensions``` values of a given profile as the elements of a given array in the same order.
