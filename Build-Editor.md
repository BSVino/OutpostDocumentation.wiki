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

![image](https://user-images.githubusercontent.com/815310/221331116-21c94fb8-6ff0-4894-9b41-6e25e7aa9248.png)

## Getting your build files

At the bottom of the list of builds in the build editor there are three buttons.
![image](https://user-images.githubusercontent.com/815310/221946209-76aaa2a2-cac9-44fc-81e6-d3c830d9c91a.png)

* "Open Steam builds directory" - Opens [Your Steam games path]\Outpost\builds. This directory contains all default builds that are delivered with the game.
* "Open your builds directory" - Opens %localappdata%\outpost\install\builds. This directory contains any custom builds that you save.
* "Open content builds directory" - Only for Outpost developers.

You can also visit your Outpost folder in Steam via the Steam UI. In the Steam library, right click and choose Properties, go to the Local Files tab, and then press this button:

![image](https://user-images.githubusercontent.com/815310/221339618-117590bf-e91c-4346-ba4d-6e505b813e3f.png)

Your builds will be in the directory builds/[your name]