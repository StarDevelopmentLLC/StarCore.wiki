I made this utility to make it easier to parse and handle different `-` prefixed flags. I have several projects where this system would be nice but I never got around to it and I didn't bother handling it, well here is one and I hope that others find it useful.  
Detailed below is how to use it and some information about this utility. 
# The Flag Interface
The first step is to look at the flag class. This is an interface to allow full customization and this allows for usage as a parent to an Enum. There is a static equals method as Java doesn't like it when interfaces provide a default implementation for it. This just checks to see if the `FlagType` and the `name` are equal to each other. The `AbstractFlag` and subsequent implementing classes define the equals method using this static method. Not all of the methods that provide values are used for each of the two types of flags, but having it all in a single interface makes design a lot easier and expansion much simpler.  
The `defaultValue()` method is used for `FlagType.COMPLEX` and the other two `valueIfPresent()` and `valueIfNotPresent()` are used for `FlagType.PRESENCE`, however it is fine to implement these values, the utility uses the `type()` method to determine how to handle a flag within a command.  
## Provided Implementations
StarCore provides a default implementation for the two types that extend from `AbstractFlag`, these are `PresenceFlag` and `ComplexFlag`. These are NOT required to be used in any way, but are provided for developers if they don't need other logic or functionality to it. You can extend these, or extend the `AbstractFlag` class if you wish.  
# Usage
The design of this library is really meant to be used on a per command basis, however the instance of flags can be reused as needed. For this example, I have a simple command that is `/test` that takes in a number 1-3 and gives back the text equivalent of that number. The implementation is simple and not shown here. Then in the CommandExecutor class for that command I have a private static inner class called `TFlags` just as a holder and organization. This isn't required. Then you can either implement the Flag interface or just define flags as fields using the convenience instance classes. Here is what I have for this example in the `TFlags` class
```java
private static class TFlags {
    public static final Flag A = new PresenceFlag("a", "A");
    public static final Flag B = new PresenceFlag("b", "B");
    public static final Flag MESSAGE = new ComplexFlag("m", "MESSAGE", "Message Nothing");
    public static final Flag TEXT = new ComplexFlag("t", "TEXT", "Text Nothing");
}
```
Then I have defined this as a field in the CommandExecutor for the command
```java
private CmdFlags flags = new CmdFlags(TFlags.A, TFlags.B, TFlags.MESSAGE, TFlags.TEXT);
```
Then that is really what you need to do to setup the utility and it can be used within the command. This is a thread-safe class as the `parse` method does it all within that method itself.  
Now in the handler for the command, the first line that I have is 
```java
args = this.flags.parse(args);
```
This will take in all of the flags and parse them based on their type. Presence flags use the `valueIf` methods to determine the behavior and the Complex types will look at the subsequent argument or in the case of a `"` it will go until the closing `"` to have value that spans multiple arguments. This method will remove the flags from the args and return the modified array back, so you can reassign it back to the same args array from the CommandExecutor. You don't need to check for arg counts either
You can get the parsed values by doing 
```java
Map<Flag, Object> flagValues = this.flags.getFlagValues();
```
Presence flags will be a boolean and complex flags will most likely be a String. For this example, I just have a for loop that prints out the values  
![](https://gyazo.com/86989aeccbe660a62b2278be3a669f36.png)  
You can see that I am using a mix of the different ways you can use it. I didn't provide `B` so its false, I did provide `A` so its true, the `MESSAGE` one I used multi-arg value feature and for the `TEXT` one I just used single arg value and the last one is the actual command argument. 