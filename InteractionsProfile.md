![InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/Images/InteractionsProfile.drawio.png)

This class defines an interaction preference. It also includes some methods that can be used to transform and manipulate the preference profile.


# Constructor and Members

### Constructor

```python 
InteractionsProfile(dimensions: dict = {}): void
```

### Members

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| dimensions: dict | {} | The dictionary of dimension keys to values. |
| __dimensionality: int | _(derived from ```dimensions```)_ | The number of dimensions of the profile. |


# Functions


```python 
init(): InteractionsProfile
```
### Description
Sets all dimensions to 0.
# 

```python 
generateCopy(): InteractionsProfile
```
### Description
Returns a copy of the caller.
# 

```python 
__normalization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ Returns a normalized copy of a given profile.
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
__randomization(profile: InteractionsProfile): InteractionsProfile
```
### Description
_(auxiliary)_ Returns a randomized copy of a given profile.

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
#



```python 
distance_between(profile_to_test: InteractionsProfile): decimal
```
### Description
Calculates the Euclidean distance between the caller and another profile.
#

```python 
sqr_distance_between(profile_to_test: InteractionsProfile): decimal
```
### Description
Calculates the squared Euclidean distance between the caller and another profile.
#


```python 
flattened(): object[]
```
### Description
Returns an array with the values of the ```dimensions``` of the caller.
#


```python 
unflatten(array: object[]): InteractionsProfile
```
### Description
Assigns the ```dimensions``` values of the caller as the elements of a given array in the same order. Returns the updated caller. 
#


```python 
unflattened(array: object[]): InteractionsProfile
```
### Description
Copies the caller and assigns the ```dimensions``` values of the copy as the elements of a given array in the same order. Returns the caller's copy. 
#


```python 
__unflatten_func(profile: InteractionsProfile, array: object[]): InteractionsProfile
```
### Description
_(auxiliary)_  Assigns ```dimensions``` values of a given profile as the elements of a given array in the same order.
