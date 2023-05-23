### 🗂General
This system is the basis for our core game mechanics. We decided on a hexagon grid system because this makes the game more varied and unique. it does oppose a programming challenge as it is different to program in regards to a square grid system. If you want to read about the problems we stumbled on with the grid system check out: [_Technical-Design_](https://github.com/Bob-Hoogenboom/Warship/wiki/Technical-Design)

### 📂Hex Tile Map
After deciding on the Hexagon grid style we began doing research on how to achieve the best looking result in Unity 3D. We found a tool from 2017 that generates Hexagon shapes from standard materials. after importing the tool in Unity 2021 it almost worked immediately after fixing some small issues. Its easy to use because its structured like the Unity Terrain Tool.

<img alt= "HexTileMap.png" src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/1fb80b8b-3e7a-46d9-beb2-90ca6f5f2c9b width = 75%>

### 📁Hexagon Grid
I found a Tutorial about how to make a hexagon tile movement system. I looked trough the tutorial and tied it to the already existing Hexagon Tile terrain tool. 

<img alt= "HexTileMap.png" src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/6c8f4429-f459-45a7-98f8-e17cf3486d7d width = 90%>

🔴 The terrain tool holds a few pieces of data, like the material of each Hexagon Tile. We can check which Tile has a specific material and put them in an array for later.

🟠 When every Tile is added to the array we can get the position of each Tile via the reference we got with the material check.

🟡 After getting all the positions we can instantiate a Tile prefab to hold information about the playing field for easy acces of data of every tile.


### 📂Polish
After the Grid was finally functional with the hexagon Terrain Tool. i could start finishing up. I wanted a cool shader for when the Tiles were selected and when the range of the selected ship was shown.
so i gave every Tile a path glow shader ,range glow shader and invisibility material. And i tied them together with a GlowManager.



  
