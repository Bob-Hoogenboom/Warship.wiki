# Pre-Production
## Concept
First we all made our concept ideas on a sheet of paper and spent more than 2 days discussing the concept. From the discussions came 4 ideas that we could vote on. from those we chose 1 and continued working with that.

To define the style we created a style guide and mood board. We also made character, ship and environment sketches. These designs we decided with the whole team which were incorporated into the game.

On a lot of paper and the whiteboard, we confirmed the gameplay design and workflow. This allows us to see every day what the intention is and what to pay attention to.

# Production
## Modeling
We chose to model in Blender. With texturing, we agreed to do it in Substance Painter.

For the polycount, we have a baseline to stay around 1000 poly's for larger objects
and to keep under 1000 poly for smaller objects.

We also export each object as an FBX.

## Engine
We decided to make the project in unity, Because we are all experienced in this engine.

The version we use in unity is: 2021.3.18f1

## Texturing
It was also agreed to keep the resolution of the textures at 1024 x 1024 for larger objects and 512 x 512 for small objects that are in the background since you are not going to see how high or low the texture quality is in the distance.

## Rigging, animation
Rigging is done in Blender and animation is also mainly in Blender. For simple animations like a 360 degree turn it can also be animated in Unity.

## Taak verdeling
We decided to work agile, which means there is not one character artist and one prop artist. Everyone picks up the tasks that have high priority in Trello, of course, we keep in mind what we are good at.

# Files
## Naming conventions
Below is the naming conventions to which we collectively adhere.

Should be always FBX by default, or if communicated otherwise with a developer/owner.
|ASSET TYPE|PREFIX|SUFFIX|NOTE|
|---|---|---|---|
|Characters|CH_|||
|Vehicles|VH_|||
|Weapons|WP_|||
|Static Mesh|SM_|||
|Skeletal Mesh|SK_|||
|Skeleton|SKEL_|||
|Rig|RIG_|||

|ASSET TYPE|PREFIX|SUFFIX|NOTE|
|---|---|---|---|
|Animation Clip|A_|||
|Animation Controller|AC_|||
|Avatar Mask|AM_|||
|Morph Target|MT_|||

|ASSET TYPE|PREFIX|SUFFIX|NOTE|
|---|---|---|---|
|Material|M_|||
|Material Instance|MI_|||
|Physics Material|PM_|||

|ASSET TYPE|PREFIX|SUFFIX|NOTE|
|---|---|---|---|
|Textures|T_|||
|Texture (Diffuse/Albedo/Base/Colour)|T_|_D||
|Texture (Normal)|T_|_N||
|Texture (Roughness)|T_|_R||
|Texture (Alpha/Opacity)|T_|_A||
|Texture (Ambient Occlusion|T_|_AO||
|Texture (Height Map)|T_|_HM||
|Texture (Emissive)|T_|_E||
|Texture (Mask)|T_|_M||
|Texture (Specular)|T_|_S|**|
|Texture (Packed)|T_|||
|Texture Cube|TC_|**||
|Media||||