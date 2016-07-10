## Get world location from map click
In this section I will explain quickly how to bind and event to event dispatcher and get the corresponding world location for the location clicked on the map. The Event dispatcher returns a vector representing the world location though with z=0, which is not surprising if you consider that the map is 2D. The second parameter that the dispatcher returns is a 2D Vector representing the click location on the map.

We continue here where the "Getting Started" section has finished, please refer to this wiki page for instruction on how to set up the project.

### Binding Event
Open up the player character blueprint where we have created the **MiniMapWidget** and pull the **MiniMap** variable into the **Event Graph** where your **Event BeginPlay** ends: 

![Add MiniMap Variable to Event Graph](http://i.imgur.com/vLxGMfS.png)

Next, pull the return pin and add a **Bind Event to MapClick** node, connect the execution pin to the new created node:

![Add a bind event to MapClick node](http://i.imgur.com/aiPWsjG.png)

Continue with pulling now the **red Event pin** and in the search box type **Add Custom Event**, this will create a new custom Event which requires some name so go ahead add add a meaningful name, mine is called "MapWasClicked".

![Create custom event](http://i.imgur.com/J3E3gPN.png)

That's it, this event will be called any time you click on the map and will proved the world location for this click. 

Just for fun, lets spawn a new pawn any time we click on the map. The 300 units which I add to Z is because the return value has z=0 so our new pawn would end up below or stuck in the floor, which is something that we don't want.

![Spawn actor at click location](http://i.imgur.com/dN4qnfw.png)

Try it out, click somewhere on the map.

Love, Damir



