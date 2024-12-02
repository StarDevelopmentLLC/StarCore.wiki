This system has had many revisions, and this is the most recent iteration of my own take on a InventoryGUI Framework. There are some plans to expand this and make more things built-in that aren't restrictive. 
# Entry Point
The entry point to this framework is the `GuiManager` class. There are multiple ways to get an instance of this class, but the simplest is to create your own instance for your plugin, or series of plugins as it keeps things neat and separate.  
## Own Instance
```java
GuiManager guiManager = new GuiManager(plugin);
guiManager.setup();
```
## From StarCore
StarCore provides a default instance of the GuiManager and this one is used in the gui sub-command, so if you want that functionality, you can use these
### StarCore Plugin Instance
If you have an instance of StarCore, you can get the GuiManager as a getter
```java
StarCore starCore = (StarCore) Bukkit.getPluginManager().getPlugin("StarCore");
GuiManager guiManager = starCore.getGuiManager();
```
### Bukkit ServicesManager
You can also get the default StarCore instance (provided no other plugin overrides this) using the ServicesManager
```java
RegisteredServiceProvider<GuiManager> rsp = Bukkit.getServicesManager().getRegistration(GuiManager.class);
GuiManager guiManager = rsp.getProvider();
```
NOTE: Do a null-check on the rsp instance before calling `getProvider()`. This is omitted here for the sake of simplicity
# Creating GUIs
This framework allows full customization of how things work, down to the events themselves, however there is a default implementation of sorts that you can use to simplify this process, it still gives you almost full control though. 
## InventoryHandler
This is the base interface of this framework and everything provided by default uses this interface, including the simplified default gui type that you can use.  
This interface handles the Click, Drag, Open and Close events and those are passed into the methods of the interface that the implementer can do what they wish. 
## InventoryGUI
This class implements the InventoryHandler interface and provides a starting point for creating Guis. It uses the `Element` class to define what goes into which slot. The current only sub-class is `Button` and this provides things based on clicking on it. Effectively it is a passthrough for the InventoryClickEvent

# Registering InventoryHandlers
You can register an InventoryHandler to the GuiManager by creating the Bukkit Inventory that it represents and then calling `registerInventory(Inventory, InventoryHandler)`. The corresponding `unregisterInventory(Inventory)` will unregister it from handling.  
If you are using an InventoryGUI, you can call `openGUI(InventoryGUI, Player)` and it will handle the opening and closing for you and the creation of the Bukkit Inventory itself. 