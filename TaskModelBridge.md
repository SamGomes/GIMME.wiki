![TaskModelBridge](https://github.com/SamGomes/GIMME/wiki/Images/TaskModelBridge.png)

The task model bridge connects the execution of the GIMME processes to the task data storage. After creating a child class, a user is required to implement several methods so that the algorithms can fetch the needed data.


# Constructor and Attributes

### Constructor

```python 
TaskModelBridge()
```

# Methods

```python 
getAllTaskIds(): int[]
```
### Description
Called by GIMME whenever a list of all task ids are needed. Must return an int[].


```python 
getTaskInteractionsProfile(taskId): InteractionsProfile
```
### Description
Called by GIMME whenever the InteractionsProfile of a certain task is needed. Must return an InteractionsProfile.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the task to consider. |


```python 
getMinTaskRequiredAbility(taskId): float
```
### Description
Called by GIMME whenever an estimation for the difficulty percentage of the task is needed. Must return an float.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the task to consider. |


```python 
getMinTaskDuration(taskId): Date
```
### Description
Called by GIMME whenever an estimation for the duration of the task is needed. Must return a Date.

### Attributes
|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerId: int | - | The id of the task to consider. |


# Example

```python
from GIMMECore import TaskModelBridge

class CustomTaskModelBridge(TaskModelBridge):
	def __init__(self, tasks):
		self.tasks = tasks

	def registerNewTask(self, taskId, description, minRequiredAbility, profile, minDuration, difficultyWeight, profileWeight):
		self.tasks[taskId] = TaskModelMock(taskId, description, minRequiredAbility, profile, minDuration, difficultyWeight, profileWeight)
	def getAllTaskIds(self):
		return [int(i) for i in range(20)]
	def getTaskInteractionsProfile(self, taskId):
		return self.tasks[taskId].profile
	def getMinTaskRequiredAbility(self, taskId):
		return self.tasks[taskId].minRequiredAbility
	def getMinTaskDuration(self, taskId):
		return self.tasks[taskId].minDuration
	def getTaskDifficultyWeight(self, taskId):
		return self.tasks[taskId].difficultyWeight
	def getTaskProfileWeight(self, taskId):
		return self.tasks[taskId].profileWeight

``` 