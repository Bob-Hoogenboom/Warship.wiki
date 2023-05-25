### 🗂General
This system is the basis for our core game mechanics. We decided on a hexagon grid system because this makes the game more varied and unique. it does oppose a programming challenge as it is different to program in regards to a square grid system. If you want to read about the problems we stumbled on with the grid system check out: [_Technical-Design_](https://github.com/Bob-Hoogenboom/Warship/wiki/Technical-Design)

### 📂Hex Tile Map
After deciding on the Hexagon grid style we began doing research on how to achieve the best looking result in Unity 3D. We found a tool from 2017 that generates Hexagon shapes from standard materials. after importing the tool in Unity 2021 it almost worked immediately after fixing some small issues. Its easy to use because its structured like the Unity Terrain Tool.

<img alt= "HexTileMap.png" src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/3b153166-7cb8-4b4b-83c6-a8018357d383 width = 75%>

### 📁Hexagon Grid
I found a Tutorial about how to make a hexagon tile movement system. I looked trough the tutorial and tied it to the already existing Hexagon Tile terrain tool. 

<img alt= "HexTileMap.png" src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/ab690e81-abfc-43b8-b432-bc134ed16412 width = 90%>

🔴 The terrain tool holds a few pieces of data, like the material of each Hexagon Tile. We can check which Tile has a specific material and put them in an array for later.

🟠 When every Tile is added to the array we can get the position of each Tile via the reference we got with the material check.

🟡 After getting all the positions we can instantiate a Tile prefab to hold information about the playing field for easy acces of data of every tile.


### 📂Polish
After the Grid was finally completely functional with the hexagon Terrain Tool. i could start finishing up. I wanted a cool shader for when the Tiles were selected and when the range of the selected ship was shown.
so i gave every Tile a path glow shader ,range glow shader and invisibility material. And i tied them together with a GlowManager.

<img alt= "HexTileMap.png" src= https://github.com/Bob-Hoogenboom/Warship/assets/55579218/f38c73cb-0ded-4353-95c4-d55b00c068a6 width = 90%>



  
