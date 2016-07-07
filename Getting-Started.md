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
In it's current version the the map texture is always centered at x=0,y=0 of the UE coordinate system, this means that either your level in UE4 must be also centered at x=0,y=0 or the texture must incorporate this offset. 

If your level (yeah, the red puddle is the level) looks like this located on the x and y plane:

![](https://s32.postimg.org/ihr4bhmz9/example1.png) 

Then the map texture **can not** look like this, it is not proportional to the level:

![](https://s32.postimg.org/awdarr2hh/example3.png)

Instead, it **must** look like this, covering the same area and having the same proportional offset to 0,0 like the level:

![](https://s31.postimg.org/y7uyxgqff/example2.png)

Another limitation is that the texture must be quadratic, **u == v**. If the level is not quadratic, then the texture can cover empty space but the dimension of the texture must have **u** equal to **v**.

### Implementing the Widget
In **your-project**, open up the Blueprint of your player character and add new **Sphere Collision** under Components, you may leave the default settings, just give it a meaningful name. The Sphere collision will be used to detect POIs in range.

![Adding Sphere Collision](https://s32.postimg.org/5wxbd0wd1/Screenshot_20160706_214415.png)

Next, under the **Begin Play** add following nodes:

![Creating the Minimap widget](https://s32.postimg.org/knx4uvfqd/Screenshot_20160706_214546.png)

Let's try to explain the numbers which I have set. The platform that you can see in my example is 1500x2000 in UE4 and it's centered at x=0,y=0 (I have moved it to x=0y=,0, by default it was at x=-210,y=0 when I've opened the project in UE4), but as explained earlier, the map texture used for the map must be quadratic, u must be equal v, so to get the right form of texture, I've added some empty white space below and above the platform on my texture so my texture has the dimension 524x524, it's quadratic. Now I've put 524 as the TextureDimension value, and the LevelDimension, is the size of UE4 space that the texture covers, in my example it's just the platform and some empty space above and below the platform, the width is 2000, so we put this value as LevelDimension.

The **POI_Tag** which is set in my example to **Enemy** is used to identify which actors should be tracked. You can use any string there but the same value must be set as tag under all your actors that you want to track later on the map. The player character doesn't need any tag. 

Next, we need to set up the material, open **/Content/MiniMap/MapMaterial** and set the texture to the images that matches your map. 

![Setting Map Material](https://s31.postimg.org/i7a6pmnaj/Screenshot_20160706_220130.png) 

Now run the project, the Map should be working now. 

Stay tuned for the POIs