## Getting Started
In this section I will try to explain how to implement the Minimap Widget in an example project, I presume you have already downloaded the the UE4_Minimap project, opened it up in UE4 and have created a new project in UE4 where you will implement the Minimap, further called **your-project**.

### Migrate Widgets and Material
First, we need to migrate the widgets and material. Open _**Content/MiniMap/**_ and select with Ctrl+LeftMouseClick the three assets:
- MapMaterial
- MiniMapWidget
- POI_Widget

Next, RightMouseClick one of the three assets and select _**Asset Action -> Migrate...**_ a new Window will open where you need to select the content directory of your **your-project** and confirm.

![Migrate Assets](https://s32.postimg.org/w75e36rvp/Screenshot_20160706_203332.png)

You should get a confirmation that the assets have been migrates successfully:

![](https://s31.postimg.org/6zfany64r/Screenshot_20160706_193906.png)

Open up **your-project** now and make sure that there is a _**/Content/MiniMap/**_ directory and that it contains the three assets we've just migrated. You can close the UE4_Minimap project now. 

### Preparing the project
In it's current version the the map texture is always centered at x=0,y=0, this means that either your level in UE4 must be also centered at x=0,y=0 or the texture must incorporate this offset. 

If your level looks like this:

![](https://s32.postimg.org/ihr4bhmz9/example1.png) 

Then the map texture can't look like this:

![](https://s32.postimg.org/awdarr2hh/example3.png)

Instead, it must look like this:

![](https://s31.postimg.org/y7uyxgqff/example2.png)

Another limitation is that the texture must be quadratic, x=y.

### Implementing the Widget
In your-project, open up the Player Character 