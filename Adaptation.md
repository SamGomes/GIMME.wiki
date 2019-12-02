# Adaptation

![Adaptation](https://github.com/SamGomes/GIMME/wiki/Images/Adaptation.png)

**Adaptation** encapsulates all the functionalities of GIMME. It is the highest level class, responsible for initializing and executing adaptation iterations. 
As instances of Adaptation can be initialized and executed whenever, adaptations can dynamically be reconfigured with different arguments. No coupling exists between the player and task models and Adaptation and so, even if the number of players or tasks change, the module can be executed.

# Constructor and Attributes

### Constructor

```python 
Adaptation()
```

# Methods

```python 
init(playerModelBridge, taskModelBridge, regAlg, configsGenAlg, name): void
```
### Description
This module initializes the Adaptation, getting it ready for the execution of iterations.

### Parameters

|Name: expected type| Default value | Description|
|----------------------------------------------------------------|--------------------|-----------------------------------------------------------------|
| playerModelBridge: [PlayerModelBridge](https://github.com/SamGomes/GIMME/wiki/PlayerModelBridge) | - | The connector for the players data model |
| taskModelBridge: [TaskModelBridge](https://github.com/SamGomes/GIMME/wiki/TaskModelBridge) | - | The connector for the tasks data model |
| regAlg: [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) | RegressionAlg() | The regression algorithm to be used in the adaptation iterations |
| configsGenAlg: [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) | ConfigsGenAlg() | The configurations (coalitions structure) generation algorithm to be used in the adaptation iterations |
| name: string | <empty string> | A name for the Adaptation (for debug or if identification is needed) |

# 

```python 
getName(): string
```
### Description
This method returns the name of the associated Adaptation instance.
# 

```python 
iterate(currIteration): Dictionary { groups: int[][], profiles: InteractionsProfile[], avgStates: PlayerState[])
```
### Description
This method triggers the beginning of a new iteration using the current Adaptation configuration.

|Name: expected type| Default value | Description|
|----------------------------------------------|-------------------------|------------------------------------------------------------|
| currIteration: int | - | This iteration is the <currIteration>nth iteration |
# 

```python 
organizePlayers(): Dictionary { groups: int[][], profiles: InteractionsProfile[], avgStates: PlayerState[])
```
### Description
This method calls the configuration generation algorithm to return a new configuration.

# 

```python 
selectTask(bestConfigProfile, avgState): int
```
### Description
This method selects a new task tailored to a group through its profile and average state. It returns the id of that task in the TaskModelBridge.


|Name: expected type | Default value |  Description|
|----------------------------------------------|--------------------------|-----------------------------------------------------------|
| bestConfigProfile: [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile) | - |  the profile to consider |
| avgState: PlayerState | - |  the average state to consider |

# 

# Example

```python

playerBridge = MockedPlayerModelBridge()
taskBridge = MockedTaskModelBridge()

statisticsCourseAdapt = Adaptation()
statisticsCourseAdapt.init(playerBridge, taskBridge, regAlg = KNNRegression(3), configsGenAlg = GIMMEConfigsGen(numberOfConfigChoices=50, preferredNumberOfPlayersPerGroup = 5, PlayerCharacteristics(ability=0.5, engagement=0.5)), fitAlg = WeightedFitness(), name="Statistics Course Adaptation")

#do 50 iterations of statisticsCourseAdapt and print each chosen configuration
for i in range(50):
    print(statisticsCourseAdapt.iterate()["groups"]) #print chosen configuration
```