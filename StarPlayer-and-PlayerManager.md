These two classes work hand-in-hand with each other and provide a way to store information about a player and use it in plugins.  
There is also custom data support, however I caution on using non-serializable types from BoostedYAML, and keep the keys simple otherwise it gets interesting and there isn't support for that. I do plan to expand this to have a custom data interface that will provide a standard way of having complex data.  
StarCore provides the following information (Will be updated based on added features)
- uniqueId (Identifier)
- playtime
- lastlogin
- lastlogout
- name (Cached or uses online data)