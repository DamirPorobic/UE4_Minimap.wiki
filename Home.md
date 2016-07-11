Welcome to the UE4_Minimap wiki!

This is a sample project showing the MiniMap Widget for Unreal Engine 4. The widget currently uses only Textures and no SceneCapture2D, it's build completely in Blueprint.

### Features
MiniMap Widget currently has following features implemented.

**Map based on textures (Material)**  
In current version the widget supports only maps based on textures. The textures must be in a quadratic form and cover an quadratic area of the UE space which is centered around x=0 and y=0.

**Customizable size and position**  
The Map widget can be set to any size as long as the width and height are same. The widget is placed on a canvas panel and can be docked anywhere in the viewport. 

**Zooming**  
The map can be zoomed in and out. The zoom level can be adjusted from blueprint externally.

**Dynamic POIs (Points of Interest)**   
The widget uses a collision sphere around the player character and detects bign and end overlap events. When such an event happens, the widget checks for specific tags under the actor and based on that adds POIs to the map and keeps track of them. When the actors leave the collision sphere, the POIs are removed.

**Static POIs (Points of Interest)**  
Static POIs can be manually added and will be tracked always on the map even when out of range the POIs will be shown on the corner of the map and point in direction of that actor, which is useful for point to some game objectives or location further away.

**Map to World translation**  
Clicking on the map will trigger an event dispatch which provides the map click location and the click  location translated to world location.




### Roadmap
Following features will be implemented in near future.

**Map using SceneCapture2D**  
Choose between using a texture or SceneCapture2D as the map source.

**Full size map**  
Open up the small mini map and present only static POIs like land marks. 

**Customizable icons for POIs**  
Use different icons for POIs instead of only changing colors.

**Changing texture maps on during game**
Some option to change maps during game in cases like changed environment or different floors  




Let me know if you would like to see more features.
