## 🗂General

For our Design we want to make a Turn-Based Strategy game with Hexagon Tiles. We quickly found a cool tool that generates Hexagon Tiles like Unity's terrain tool with just a simple Material. However letting the player move across these generated Tiles proved to be a challenge as the Tiles hold little information once they are created.

## 📂Tile System
### 📄1st attempt

we remade the Tile System 2 Times. As I looked at the Hexagon Tiles that were created with the tool I figured out that its just as a square tile system but with an offset every other row. And from a previous project I knew how to make a normal square grid so I started making a square grid with tiles the size of the Hexagons Diameter. 

<p float="left">
  <img src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/e762eda4-f031-427f-bf42-935588c6641a width= 75% height = auto/>
 </p>

I eyeballed the diameter value a bit the first time. after making the grid I had a hard time figuring out how the player could move the ships around and after a few trials and errors I kind off gave up on this attempt as I saw a lot of ways I could have done this different and I was very stuck with the code I had settled on this attempt.

<p float="left">
  <img src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/44d331ae-afb2-4216-8c4c-ced6e279e7a7 width= 55% height = auto/>
 </p>

### 📄2nd attempt

I found a Tutorial about how to make a hexagon tile movement system. I looked trough the tutorial and tied it to the already excisiting Hexagon Tile terrain tool. The hexagons do keep track of their positions once they are created and I can get their Material properties too. So I made a system that checks which Tiles have the 'Water' material and then it instantiates a Tile prefab on the exact center of every Tile with the 'water' material. The prefab is needed to store and get information about the tile on the go.

<p float="left">
  <img src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/0512025b-a58e-4b3a-9749-8046d657193f width= 55% height = auto/>
 </p>

More detail about this attempt can be found in [Hexagon-Grid-System](https://github.com/Bob-Hoogenboom/Warship/wiki/Hexagon-Grid-System)

## 📂Resolution

This game is currently run with a resolution of 1920 x 1080 pixels. 
Due to some systems running on the amount of pixels on the screen, it may bug when you use a lower resolution. <br>

While developing this game, we found a lot of bugs when changing the resolution in-game. When dragging with the camera, or sometimes pressing a button; it will lead to some misplacements of the buttons, or the camera being transported to the wrong position. <br>

<img src= https://github.com/Bob-Hoogenboom/Warship/assets/54799111/5728120b-20ef-4b85-ae62-223882b0d2c8 width= 55% height = auto/> <br>


While there are multiple options for resolutions in-game right now, it is recommended that you will use the standard 1920x1080 to get the best gaming experience. But we have to manually fix every button to an ankhor point and change the way the camera calculates with pixel resolution in the future and test it a lot.



