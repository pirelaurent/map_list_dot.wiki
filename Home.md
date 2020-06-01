# About MapList 
To have a polymorphic structure, sometimes a Map, sometimes a List, we design MapList as an ancestor of two specialized classes :  MapListList and MapListMap 
## mixin 
Wen need to be able to detect what is a MapList at any time, using _is List_ or _is Map_  
The class are designed as flollow:  

`class MapListList extends MapList with ListMixin`     
`class MapListMap extends MapList with MapMixin `   

