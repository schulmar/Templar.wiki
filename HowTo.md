This is a short how to for using Templar as template debugger.
Most of the information has been extracted from this talk: ​https://www.youtube.com/watch?v=i0bzwHBiNc4

## Basics and stepping
 After loading a trace (File -> Open Trace) the source code of the compiled file will be visible.

The buttons "Rewind" (<img alt="Image of the rewind button in Templar" src="https://github.com/schulmar/Templar/raw/master/icons/rewind.png" width="16px" />) and "Fast Forward" (<img alt="Image of the fast forward button in Templar" src="https://github.com/schulmar/Templar/raw/master/icons/fastforward.png" width="16px" />) allow to jump to the start and end of all instantiations. With the help of "Previous step" (<img alt="Image of the step back button in Templar" src="https://github.com/schulmar/Templar/raw/master/icons/back.png" width="16px" />) and "Next step" (<img alt="Image of the step forward button in Templar" src="https://github.com/schulmar/Templar/raw/master/icons/forward.png" width="16px" />) one can step backwards and forwards through instantiations. If the follow node button (<img alt="Follow node button in Templar" src="https://github.com/schulmar/Templar/raw/master/icons/follow.png" width="16px" />) is activated (pressed in), the graph will automatically center on the node of the current event while stepping. Else, it will stay at the current position.

In the graph view the whole instantiation graph can be seen:

![An example graph midway through instaniation](http://i.imgur.com/ImtOWkW.png)

In this graph the nodes signify template instantiations (angle boxes) or memoizations (ellipses). Edges show the dependency of one template on another. The color of a node indicates the current status of the template instantiation/memoization: Grey means the node has not yet been reached. Orange means the node is being instaniated (right now). Green means the node has been instantiated.

While stepping through the instantiation the code browser will show the relevant section of the source code. Below the source code browser the type of the current event (Begin/End? of instantiation), the kind (Instantiation, Memoization), the name and the file position of the relevant code are displayed. Besides this a list of all instantiations that have begun but not yet ended is shown (you can select them to jump to them in the graph/source code browser)