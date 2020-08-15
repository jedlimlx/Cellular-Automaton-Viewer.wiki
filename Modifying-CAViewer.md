Modifying the GUI
-----------------
You will need to install [SceneBuilder].

CAViewer uses the MVC or Model, View, Controller framework. <br>
[Model] contains the classes the run the simulation as well as search programs. <br>
[Controller] contains the event handling classes and the dialogs. <br>
[Resources] contains the resources needed to render the application such as the *.fxml files and icons. <br>

[main.fxml] contains the GUI of the main window. Open it in [SceneBuilder] to modify it. <br>
Events from [main.fxml] are handled by [MainController.java]. See the comments / javadoc in [MainController.java] for more information.<br>

[Model]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/sample/model
[Controller]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/sample/controller
[Resources]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/resources
[SceneBuilder]: https://gluonhq.com/products/scene-builder/
[main.fxml]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/resources/main.fxml
[MainController.java]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/sample/controller/MainController.java

Adding custom rule families
-----------------

*Note: Documentation under construction*

Adding custom named neighbourhood types
-----------------
1. Add a generator function in [NeighbourhoodGenerator.java]. 
It should generate an array of Coordinates.
2. Add a new case in the switch in the *generateFromSymbol* method.
3. If the neighbourhood has weights, add another generator function for the weights. 
It should generate an array of integers which correspond to the weights of each of the 
coordinates in the first generator function.
4. Add a new case in the switch in the *generateWeightsFromSymbol* method.
5. Finally, add the symbol used to the static *neighbourhoodSymbols* variable.

[NeighbourhoodGenerator.java]: https://github.com/jedlimlx/Cellular-Automaton-Viewer/tree/master/src/main/java/sample/model/NeighbourhoodGenerator.java
