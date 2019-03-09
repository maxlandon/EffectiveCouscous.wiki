The Code Structure of EffectiveCouscous is devised around several key principles and constraints. These constraints might be imposed by: 

* The Maltego client, 
* The Canari Framework (Python tool for writing transforms and their entities),
* Other needs and problems we might have identified, such as time-saving or practicality constraints.

________
As of now, the following principles and constraints that drive this project are:

* Maltego imposes a Java-based namespace structure for Entities.
* As such, the inheritance of Transforms by Entities is heavily influenced by this namespace.
* A strict need for similarity between Entities and Transforms code base.

_Consequently, devising a unified structure in the Python code was utterly important, so that both developers and users can easily access it for maintenance/enhancement/additions._

* [Transform Code Structure](https://github.com/maxlandon/EffectiveCouscous/wiki/Transform-Code-Structure)
* [Entity Code Structure](https://github.com/maxlandon/EffectiveCouscous/wiki/Entity-Code-Structure)
