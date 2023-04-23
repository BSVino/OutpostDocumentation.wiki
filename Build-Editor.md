The Build Editor lets you save your build to the hard drive separate from a save game and edit your build from ingame. Your build file can then be sent to others and loaded into any game.

[Video (and probably less up to date) version of this tutorial](https://youtu.be/YA02J1B-Txc)

## Loading the game with the build editor

Make sure you are running the game in developer mode. Right click on Outpost in your Steam library and go to properties:

![image](https://user-images.githubusercontent.com/815310/221330493-366eaa2c-99e9-44e4-b9ef-7755c204f92b.png)

Then make sure the advanced launch options say "-dev" in them.

![image](https://user-images.githubusercontent.com/815310/221330523-d5d01cbb-b77c-46d1-a970-24a632703622.png)

Now when you load Outpost the console will appear on load. Press ~ to make it go away and resume your game as usual.

## Starting a new build

First, open the console. It will be this key on your keyboard:
![image](https://user-images.githubusercontent.com/815310/222927818-139e1492-0b17-4fe2-b822-ca3eefd0a3ac.png)

You can open the Build Editor by choosing Tools -> Build Editor from the console menu.

![image](https://user-images.githubusercontent.com/815310/221330626-7f24ad77-e70d-4204-b114-b81055b5945b.png)

The Build Editor Info window will appear:

![image](https://user-images.githubusercontent.com/815310/221330689-c5273300-ccd3-4c8f-9f14-b644f178960a.png)

This window has two parts. On the left it shows you what build is loaded. On the right it shows you what outpost is linked. Currently there is no build loaded and no linked outpost. Whatever build you have loaded is the file that will be saved to when you make changes, and whatever outpost you have linked is the outpost that you can build on in order to send changes to the build file.

To create a new build, you need to select an outpost in the world. If you're nearby to an outpost, the button "Select the nearby outpost" will appear to help you.

Once the outpost with your build is selected then you can use this window to create a new build:

![image](https://user-images.githubusercontent.com/815310/221330848-bfbd30be-0c8f-42b3-b2b7-52e460d2c840.png)

Your new build has been created. The build info is on the left and the linked outpost is on the right:

![image](https://user-images.githubusercontent.com/815310/221330867-400de529-2c27-4c01-ae52-ec8dd752e696.png)

For as long as your build is loaded and the outpost is linked, every change you make to blocks near this outpost will automatically be saved.

## Continuing a previous build

When you load the game again go to your outpost and select it as before, and then this panel will appear on the right:

![image](https://user-images.githubusercontent.com/815310/221330978-12a1d536-90d8-41f9-b6f6-9e02962a03fc.png)

Press "Load and link" and the editor will automatically load your build (see the left panel) and link it to this outpost (see the right panel)

![image](https://user-images.githubusercontent.com/815310/221331033-c7672101-3579-4a14-a72f-025ee30187d8.png)

You are ready to continue your build.

## Placing your build in a new location

Load your build and make sure that it is not linked to any outpost.

![image](https://user-images.githubusercontent.com/815310/221331065-6b7646e4-7b8f-4829-bc66-adf309accf56.png)

This button will appear. Go to where you want your build to appear. Pressing it will drop your build in front of you.

![image](https://user-images.githubusercontent.com/815310/233813108-c6163d98-21dc-437a-bddb-83fc6c2cb712.png)

"Calculate rotation from terrain" will use hints from any terrain markers in your build to rotation your build to match the gradient of the terrain. If your terrain has no markers or if the markers are flat then your build will spawn with an arbitrary rotation. If this checkbox is off then your build will spawn using your player character's rotation.

"Calculate offset from terrain" will spawn your build using a vertical offset that is calculated using the data from the build's terrain markers. If there is no way to spawn the build such that all terrain markers are satisfied given the current terrain then the build will not be spawned and a message will be printed to the log. If you turn this checkbox off then you can manually specify an offset (in meters) to use to spawn the build. The default is 0.3. Spawning with this checkbox off will never fail.

You can use these features to simulate how Outpost may spawn your build in different terrain situations.

## Getting your build files

At the bottom of the list of builds in the build editor there are three buttons.
![image](https://user-images.githubusercontent.com/815310/221946209-76aaa2a2-cac9-44fc-81e6-d3c830d9c91a.png)

* "Open Steam builds directory" - Opens [Your Steam games path]\Outpost\builds. This directory contains all default builds that are delivered with the game.
* "Open your builds directory" - Opens %localappdata%\outpost\install\builds. This directory contains any custom builds that you save.
* "Open content builds directory" - Only for Outpost developers.

You can also visit your Outpost folder in Steam via the Steam UI. In the Steam library, right click and choose Properties, go to the Local Files tab, and then press this button:

![image](https://user-images.githubusercontent.com/815310/221339618-117590bf-e91c-4346-ba4d-6e505b813e3f.png)

Your builds will be in the directory builds/[your name]

## Terrain Markers

Builds that have been integrated into Outpost will spawn randomly around the planets. They could spawn in any location and on any type of terrain, flat or steep or bumpy or smooth. _Terrain markers_ are a way to mark your build up with tags that tell Outpost what type of terrain it will be possible to spawn your build on and how to position your build when it spawns.

To create a terrain marker, first make sure you have a build and an outpost linked as per the above instructions. When you do, a toolbar should appear called the "Build Editor Toolbar". On this toolbar will be a section for manipulating terrain markers.

![image](https://user-images.githubusercontent.com/815310/233812919-448d22ad-7941-4647-96f2-84e1f2e8a061.png)

Click "Create Terrain Marker". You are now in terrain marker creation mode. Click a block in your build to add a terrain marker to it. Your new terrain marker should look like this:

![image](https://user-images.githubusercontent.com/815310/233812952-8e1cfc44-46df-4cd1-b78a-4ce6bd0ebc67.png)

A terrain marker is two points connected by a line, each point denoted by a crosshatch. The top point indicates that the build should never spawn such that the terrain passes above the top point. The bottom point indicates that the build should never spawn such that the terrain passes below the bottom point. In other words, the build will be positioned such that the terrain will always pass between the top and bottom cross hatches.

When a terrain marker is selected, this panel will appear that allows you to edit the terrain marker by hand:

![image](https://user-images.githubusercontent.com/815310/233813014-e16c3718-c45f-4434-9bd0-40036b6206bd.png)

X Y and Z let you modify the position of the top point of the terrain marker. "Buffer" specifies the distance between the top point and the bottom point. In other words, the bottom point will rest at "Buffer" blocks below the top point. The "buffer" parameter should never be less than 1 or your build will never spawn.

You can also use this panel to delete a terrain marker.

It is recommended that you have at least three terrain markers in your build, spaced out as evenly as possible. Remember to give terrain markers as much buffer as is feasible, to make sure your build can spawn in as many places as possible.


## Block Extenders

Builds can spawn on any kind of terrain, even possibly uneven terrain, but some builds still want to ensure that the builds touch the ground on all sides. _Block extenders_ are a way to mark your build up with tags that tell Outpost to extend a certain block down below the ground to make sure that your build always touches the ground.

To create a block extender, first make sure you have a build and an outpost linked as per the above instructions. When you do, a toolbar should appear called the "Build Editor Toolbar". On this toolbar will be a section for manipulating block extenders.

![image](https://user-images.githubusercontent.com/815310/233813349-541bfde6-662b-49fe-b618-22fe7fbd3c9e.png)

Click "Create Block Extender". You are now in block extender creation mode. Click a block in your build to add a block extender to it. Your new block extender should look like this:

![image](https://user-images.githubusercontent.com/815310/233813381-572b0802-63ce-43a0-b3e1-2982396c0e94.png)

The block above is currently embedded in the terrain. In this case, or in the case that the block is spawned below the terrain, nothing will happen. However, whenever this block is spawned above the terrain the block specified will be repeated all the way to the ground, like the following image, in which the build was spawned on a steep incline but the block extenders ensured that the build's blocks extend all the way to the ground:

![image](https://user-images.githubusercontent.com/815310/233813516-255c37dd-eaba-43e9-99d3-e0fc2f208c01.png)

When a block extender is selected, this panel will appear that allows you to edit the block extender by hand:

![image](https://user-images.githubusercontent.com/815310/233813537-4c299341-6c30-4f24-a110-6923da1e48fa.png)

X Y and Z let you modify the position of the block to be extended. You may move X Y and Z around but note that if the block extender is on an empty block then it will do nothing.

You can also use this panel to delete a block extender.