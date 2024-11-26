This class is a wrapper for `BukkitRunnable` that had some metrics built into the class  
You must implement the `onRun` method for your functionality part of it. The `run` method is where the performance checking is handled  
This class is a generic class that is based on a `JavaPlugin` instance  

# Example Thread
```
public class AnnouncementThread extends StarThread<StarCore>  {
    public AnnouncementThread(StarCore plugin) {
        super(plugin, 20L, false);
    }

    @Override
    public void onRun() {
        Bukkit.getConsoleSender().sendMessage("Hello");
    }
}
```