### Introduction
In this section I will try to explain how to implement the Minimap Widget in an example project, I presume you have already downloaded the the UE4_Minimap project, opened it up in UE4 and have created a new project in UE4 where you will implement the Minimap, further called **your-project**.

### Migrate Widgets and Material
First, we need to migrate the widgets and material. Open **Content/MiniMap/** and select with Ctrl+LeftMouseClick the three assets:
- MapMaterial
- MiniMapWidget
- POI_Widget

Next, RightMouseClick one of the three assets and select **Asset Action -> Migrate...** a new Window will open where you need to select the content directory of your **your-project** and confirm.

![Migrate Assets](https://s32.postimg.org/w75e36rvp/Screenshot_20160706_203332.png)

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

![Creating the Minimap widget](https://s32.postimg.org/jqnhueoit/Screenshot_20160707_192911.png)

Just add a **CreateWidget** node, then select the widget class to use, which is the MiniMapWidget, and add the output to the **Viewport**. On the Create Widget node I have set two numbers, the first is 2000, this is the **LevelDimension** mentioned eralier, as width and height are equal, it's enough to set only one of them. The second number is **TextureDimension** set to 494, this is the dimension of the texture I've used, which is 494x494 pixels, again, it's enough to set only one number.

The **POI_Tag** which is set in my example to "Enemy" is used to identify which actors should be tracked. You can use any string there but the same value must be set as tag under all your actors that you want to track later on the map. The player character doesn't need any tag. 

Next, we need to set up the material, open **/Content/MiniMap/MapMaterial** and set the texture to the images that matches your map. 

![Setting Map Material](https://s31.postimg.org/qg6wcwnu3/Screenshot_20160707_200624.png) 

Ok, the map should be working now. One last step is to add the correct tag to the pawns that we will track on the map. I've just created some dump actors and added tag "Enemy", which we have set in the previous step when creating the Widget.

![Adding the tag to pawns.](https://s32.postimg.org/hhstn7gpx/Screenshot_20160707_201506.png)  

Voilà, you may hit play and check out how the map works.

![Presenting the map](https://s31.postimg.org/xbbil60d7/Screenshot_20160707_202029.png)

Love, Damir