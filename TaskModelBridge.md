![TaskModelBridge](https://github.com/SamGomes/GIMME/wiki/Images/TaskModelBridge.drawio.png)

The task model bridge connects the execution of the GIMME processes to the task data storage. After creating a child class, the programmer is required to implement several methods so that the algorithms can fetch task data.


# Constructor and Attributes

### Constructor

```python 
+ TaskModelBridge(): void
```

# Methods

```python 
+ getAllTaskIds(): int[]
```
### Description
A method called whenever a list of all task ids are needed. Must return an int[].


```python 
+ getTaskInteractionsProfile(taskId: int): InteractionsProfile
```
### Description
A method called whenever the InteractionsProfile of a certain task is needed. Must return an InteractionsProfile.
#

```python 
+ getMinTaskRequiredAbility(taskId: int): decimal
```
### Description
A method called whenever an estimation for the difficulty percentage of the task is needed. Must return an float.
#

```python 
+ getMinTaskDuration(taskId: int): Date
```
### Description
A method called whenever an estimation for the duration of the task is needed. Must return a Date.
#

```python 
+ getTaskInitDate(taskId: int): Date
```
### Description
A method called whenever the initial date of a task is needed. Must return a Date.
#


```python 
+ getTaskFinalDate(taskId: int): Date
```
### Description
A method called whenever the final date of a task is needed. Must return a Date.
#


```python 
+ getTaskDifficultyWeight(taskId: int): decimal {0.0..1.0}
```
### Description
A method called to find the importance given to the difficulty when selecting a task. Must return a decimal number ranged between 0.0 and 1.0.
#


```python 
+ getTaskProfileWeight(taskId: int): decimal {0.0..1.0}
```
### Description
A method called to find the importance given to the interaction profile when selecting a task. Must return a decimal number ranged between 0.0 and 1.0.
#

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