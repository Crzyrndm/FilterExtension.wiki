Key: "moduleTitle"  
Matches the ingame name of a module (displayed in the part right click menu). This only requires a partial match

Key: "moduleName"  
Matches the cfg name of a module. This only requires a partial match

Key: "name"  
Matches the name of a part defined in its cfg. This requires an exact match and will only ever match a single part

Key: "title"  
Matches the ingame name of a part. This requires a partial match

Key: "resource"  
Matches to a resource contained by the part. This requires an exact match

Key: "propellant"  
Matches to a resource consumed by an engine. This requires an exact match

Key: "tech"  
Matches to a technology name as defined in the part cfg. This requires an exact match

Key: "manufacturer"  
Matches to a part manufacturer. This requires an exact match

Key: "folder"  
Matches to a GameData (ie. mod) folder name. This requires an exact match

Key: "category"  
Matches to a part category as listed ingame ("Pods", "Engines", "Fuel Tanks", etc.). This requires an exact match

Key: "size"  
Matches to a stack node size used by the part. Any stack node on the part matching will give a match

Key: "crew"  
Matches to the crew count of a part.

Key: "custom"  
Use a comparison method defined internally. Available checks can be found [here](https://github.com/Crzyrndm/FilterExtension/wiki/Custom-Filters)