# Getting Started

To begin you need to create a UML project. If you don't know how to do that go here : [Create a project](http://www.umldesigner.org/tutorials/tuto-create-project.html)

Then, the simulator need a specific structure to work. It can't work with only a State Machine Diagram or a Class diagram. You need some specific features.

To explain how to do that, we will rely on an example. The example is simple, it is just a ping-pong. We will have a ping class which send an event to a pong class and when pong receive this event, it send a new one to ping.

## Class

To begin you need to define your class. So define the Ping class and the Pong class.

Then you will define a `SUS` class it is your main class in fact. In this class you will create a representation with all you class and this event enter each class. You can see my representation on the next picture.

## State Machine

Each Class need a State Machine Diagram.
