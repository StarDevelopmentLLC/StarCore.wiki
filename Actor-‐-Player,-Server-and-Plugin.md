The `Actor` class and it's sub classes allow a way to send messages on an arbitrary actor without having to worry about checking it.  
The `Actor.of()` method will handle this automatically and all `of()` methods cache the values.  
Players are prioritized first in the generic `of(Object)` method