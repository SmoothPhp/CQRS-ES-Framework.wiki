# Events

Events are the for ES applications. To make live easier we have a guide for creating them


Rules
- Events must implement the ```SmoothPhp\Contracts\EventSourcing\Event``` interface
- Events must be Serializable by implementing ```SmoothPhp\Contracts\Serialization\Serializable```
- Events should have the aggregate id 
- Events should record some changed at time. 
- Events names should be past tense
- Events should contain the aggregate name. (If you convert the event name to lower case and add spaces it should make sense. )



