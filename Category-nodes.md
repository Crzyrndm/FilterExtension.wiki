Category nodes define a new category that can hold subcategories. Categories themselves have only three properties, the title or name, the icon, and the colour.

Key: "title"  
sets the displayed name of a category

Key: "icon"  
the name of the icon to be used to represent the category

Key: "colour"  
The colour to be used for the category. This is an ARGB or RGB colour defined in hexadecimal

Optional keys  
Key: "type"  
As of v1.4, type is used to auto-generate certain subcategories. The only supported type currently is "mod" which generates the stock Filter by Function sub-categories for a list of mods

Key: "value"  
For the mod type, this specifies the folders that are to be included in the procedural sub-categories. Seperate multiple values using comma's (modFolder1, ModFolder2, etc.) to group mods together