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
| dimensionality: int | _(derived from ```dimensions```)_ | The number of dimensions of the profile. |


# Methods


# 
```python 
+ reset(): void
```
### Description
It sets all dimensions to 0.
# 

```python 
+ init(): void
```
### Description
_(legacy)_ This method is equivalent to ```reset()```.
# 

```python 
+ generateCopy(): InteractionsProfile
```
### Description
It returns a copy of the caller.
# 

```python 
- normalization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ A method that returns a normalized copy of a given profile.
# 

```python 
+ normalize(): InteractionsProfile
```
### Description
It normalizes the caller and returns it.
# 

```python 
+ normalized(): InteractionsProfile
```
### Description
It returns a normalized copy of the caller.




# 
```python 
- randomization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ A method that returns a randomized copy of a given profile.

# 
```python 
+ randomize(): InteractionsProfile
```
### Description
It randomizes the caller and returns it.

# 
```python 
+ randomized(): InteractionsProfile
```
### Description
It returns a randomized copy of the caller.
#




```python 
+ distanceBetween(profileToTest: InteractionsProfile): float
```
### Description
A method that calculates the Euclidean distance between the caller and another profile.
#

```python 
+ sqrDistanceBetween(profileToTest: InteractionsProfile): float
```
### Description
A method that calculates the squared Euclidean distance between the caller and another profile.
#


```python 
+ flattened(): object[]
```
### Description
It returns an array with the values of the ```dimensions``` of the caller.
#


```python 
+ unflatten(array: object[]): InteractionsProfile
```
### Description
It assigns the ```dimensions``` values of the caller as the elements of a given array in the same order. Returns the updated caller. 
#


```python 
+ unflattened(array: object[]): InteractionsProfile
```
### Description
It copies the caller and assigns the ```dimensions``` values of the copy as the elements of a given array in the same order. Returns the caller's copy. 
#


```python 
- unflattenFunc(profile: InteractionsProfile, array: object[]): InteractionsProfile
```
### Description
_(auxiliary)_  A method that assigns ```dimensions``` values of a given profile as the elements of a given array in the same order.
