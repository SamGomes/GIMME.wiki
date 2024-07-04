![Architecture](https://github.com/SamGomes/GIMME/wiki/Images/Architecture.drawio.png)

GIMME is divided in several sub-modules. The relations between them are illustrated above:
the class [Adaptation](https://github.com/SamGomes/GIMME/wiki/Adaptation) uses [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) to select an adequate group organization in each call; [ConfigsGenAlg](https://github.com/SamGomes/GIMME/wiki/ConfigsGenAlg) uses [RegressionAlg](https://github.com/SamGomes/GIMME/wiki/RegressionAlg) to predict new player states and evaluate the quality of a configuration; Finally, all submodules use the auxiliary structures [InteractionsProfile](https://github.com/SamGomes/GIMME/wiki/InteractionsProfile), [PlayerCharacteristics](https://github.com/SamGomes/GIMME/wiki/PlayerCharacteristics), [PlayerState](https://github.com/SamGomes/GIMME/wiki/PlayerState) and [PlayerStateGrid](https://github.com/SamGomes/GIMME/wiki/PlayerStateGrid).
Alongside, [Model Bridges](https://github.com/SamGomes/GIMME/wiki/Model-Bridges) allow transparent model connections whenever data needs to be fetched.

_Note: Throughout our schematic representations we will use some visibility notation for attributes and methods in classes. Even so, these are purely conceptual although they should be considered for good practice. Keep in mind that, due to programming limitations, attributes and methods are currently fully visible in each class._

