### Introduction
In this section I will try to explain how to implement the Minimap Widget in an example project, I presume you have already downloaded the the UE4_Minimap project, opened it up in UE4 and have created a new project in UE4 where you will implement the Minimap, further called **your-project**.

### Migrate Widgets and Material
First, we need to migrate the widgets and material. Open **Content/MiniMap/** and select with Ctrl+LMB the three assets:
- MapMaterial_M
- MiniMapWidget
- POI_Type_S
- POI_Widget
- view_angle_T

Next, RMB Click one of the three assets and select **Asset Action -> Migrate...** a new Window will open which informs you what assets will be migrated, confirm that, this will open a new window where you need to select the content directory of **your-project** and confirm.

![Migrate Assets](http://i.imgur.com/mCgWtQU.png)

You should get a confirmation that the assets have been migrates successfully:

![](https://s31.postimg.org/6zfany64r/Screenshot_20160706_193906.png)

Open up **your-project** now and make sure that there is a **/Content/MiniMap/** directory and that it contains the three assets we've just migrated. You can close the UE4_Minimap project now. 

### Preparing the project
In it's current version the the map texture that you use in the material is always centered at (aligned to) x=0,y=0 of the UE4 coordinate system, what does that mean? It means that when your level is starting at x=200,y=200 in UE4 and continues then down the positive x axis, then the texture which represents a map of this level must have this same proportional offset. 

Let's add some pictures to the discussion. This is a professional drawing of the **Unreal Engine Top Down** Example, looking from top. Notice how the platform is not centered, but slightly moved up, that's default when you create this example project. The dimension of this platform in UE4 is 1500x2000.

![Level on the x and y plane in UE4](https://s31.postimg.org/65n2k9se3/map.png)

Now, when you want to represent this platform as a map, you need to cover a quadratic area, this would be the **dotted square**. Note that this is the smallest area that must be captured to have the whole platform covered and still have the quadratic form, you could capture more space as long the width and height are equal. The space that you have captured is the **LevelDimension**, in my case here it is 2000x2000, the width and height of the dotted square, we will need this value later.

![Space that needs to be captured by the map](https://s31.postimg.org/ajge4v763/map2.png)

The final texture would look something like this:

![Final texture](https://s32.postimg.org/pc99h93p1/map3.png)

So, the texture used for the map, must be quadratic and a proportional representation of your level. The dimension of the texture is not important, though we will need it for calculation.

### Implementing the Widget
In **your-project**, open up the Blueprint of your player character and add new **Collision Sphere** under Components, you may leave the default settings, just give it a meaningful name. The Collision Sphere will be used to detect POIs in range of the player character.

![Adding Sphere Collision](https://s32.postimg.org/5wxbd0wd1/Screenshot_20160706_214415.png)

Next, under the **Begin Play** add following nodes:

![Creating the Minimap widget](http://i.imgur.com/nEsRBqB.png)

Let's start with adding a **CreateWidget** node, here we will create a new MiniMapWidget so select the widget class to use, which is the **MiniMapWidget**, assign it to a variable for later use and add the output to the **Viewport**. On the **Create Widget** node we need to change some default values, the first is **LevelDimension**, which I have set to 2000, this is Level Dimension for this project, yours may differ, please refer to previous section for better understanding. The second value that we need to change is **TextureDimension** which I have set to 429, this is the dimension of the texture I've used, which is 494x494 pixels, it's enough to set only one number as **u** and **v** must be equal. 
The last part on this picture that requires some explanation is the **Make Array** and **Make POI_Type_S**. The **Dynamic POI Type** parameter under the **Create Widget** is used to define different kind of dynamic POIs. For every type of dynamic POI you have you need to decide what Tag you will use, what color and if the POI should blink on the map. The Tag must be also set under the actors that you use, we will come to this step later. In my example I only want to have one type of POI, those should be red and should not blink, the tag that I have picked for those POIs is "Red" though the name could be anything as long as it matches the tag under the actor.

Next, we need to set up the material, open **/Content/MiniMap/MapMaterial** and set the texture to the images that matches your map. 

![Setting Map Material](https://s31.postimg.org/qg6wcwnu3/Screenshot_20160707_200624.png) 

Ok, the map should be working now. One last step is to add the correct **tag** to the pawns that we will track on the map. I've just created some dump actors and added tag "Red", which we have set in the previous step when creating the Widget.

![Adding the tag to pawns.](http://i.imgur.com/IKCwUi4.png)  

Voilà, you may hit play and check out how the map works.

![Presenting the map](http://i.imgur.com/LLlNnFH.png)

Love, Damir