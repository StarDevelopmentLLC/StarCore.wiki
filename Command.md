StarCore only has a single admin command for managing things related to it.  
# /starcore color
**Permission:** starcore.admin.color  
**Description:** Base command for managing the custom color code definitions. Not providing arguments will print out a help message
# /starcore color list
**Permission:** starcore.admin.color.list  
**Description:** Base command for listing the different settings. Not providing arguments will print out a help message
# /starcore color list symbols
**Permission:** starcore.admin.color.list  
**Description:** This will list out the allowed symbols in custom color codes
# /starcore color list codes
**Permission:** starcore.admin.color.list  
**Description:** This will list out the defined color codes and their hex values and where they come from
# /starcore color add \<code> \<hex> [permission]
**Permission:** starcore.admin.color.add  
**Description:** This will add a custom color identified and usable by \<code> with the color value of \<hex> and an optional [permission]
`<code>` must be in the symbol + character format as if it were to be used within messages/chat  
`<hex>` must be a valid HEX value with the first character being a `#`, 3 or 6 characters in length and each character being a-f, A-F, 0-9
# /starcore color remove \<code>
**Permission:** starcore.admin.color.remove  
**Description:** Removes the defined color identified by \<code>. This can remove colors defined by other plugins, so be careful with this command  
`<code>` must be in the symbol + character format as if it were to be used within messages/chat
# /starcore gui list
**Permission:** starcore.admin.gui.list  
**Description:** Lists all open GUIs from the GUI library contained within StarCore. This is mainly a debug command that I decided to keep in. You can't do much with it, but it's there
