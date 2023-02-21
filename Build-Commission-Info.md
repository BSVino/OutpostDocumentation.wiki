# About Outpost
Watch this video: https://youtu.be/Lg4rUOlCdGM

_Please don’t play the game until we have officially started the project! Your first experience with the game is part of the job. Keep reading!_

We want players to build their own art pieces and share them with others. This sharing aspect will be a core part of the game loop. There will also be some game-generated art that will appear in the world by default as the player explores. That’s where you come in.

# Where you come in
You’ll be building a piece of art that will be included in the game by default. During this process, you’ll work with me to improve the game. The improvements will be aimed at making it easier to create art and enabling creation of new types of art.

Part of the purpose of this exercise is to identify ways to improve the game for players who like to build art. As such, you’ll be building your art entirely with tools that are available to players. Using external tools to expedite your build is not allowed.

We will meet periodically over Discord and you’ll stream part of your build to me. Watching players/artists use Outpost is very helpful to me to figure out how I can improve the game. We will also exchange information about what you’re building and I’ll deliver you new game features as I develop them.

As part of the agreement, after the art has been included in the game, you’ll make posts on any social media networks that you are on about it and Outpost, with screenshots and links to the Outpost Steam store page.

# Art Guidelines
There are a bunch of guidelines below about what kind of art will work well, but if you have other creative ideas then let’s talk about it! I have final say over what gets made, but anything NOT including any of the below will likely be approved.
* Promoting glorifying or encouraging
* * violence
* * self harm
* * hate, prejudice, intolerance
* * Harassment
* * Symbols or icons representing the above
* Content featuring or promoting child sexual abuse, exploitation, or trafficking
* Sharing of private information
* Advertising of any kind of outside product or service
* Art created using any external tools (eg no photoshop)
* Sexual content, nudity
* Including intellectual property not belonging to the creator (eg no Pokemon)
* Includes words or letters (because that doesn’t localize)
* Overtly violent or gory, not ‘family-friendly’

# Extra info about how your art will be presented
Outpost is a game about building art that you can share with others. Eventually, exploring and finding other people’s art will give both the enjoyer and the creator a boon, encouraging players to seek out and appreciate other people’s art as part of their exploration adventure. So, large setpiece sorts of art that are visible from a distance and can be explored or viewed from many angles are the most appropriate.

Outpost is a planet exploration game, and the terrain is randomly generated and can’t be changed by players. You can add on top of the terrain but you mostly can’t modify it. However, the algorithm that finds a space for your art will be able to within reason find a space that fits a small number of constraints. For example, you can ask your art to be built on an area that is reasonably flat, but it won’t be able to find an area that is perfectly flat. While flat terrain is OK, art that takes advantage of more interesting terrain like cliffs would be welcome as well.

Players will also be able to modify your art in the game. They’ll be able to add to it or disassemble it for parts for their own art. Art that is easy/fun to extend or modify is encouraged. On the other hand, you can’t control whether players turn your art into a giant penis or whatever, so you have to be OK with that. On the other hand, it will help a lot if you do something to ask players to interact with your structure’s blocks, e.g. remove blocks to find a secret room, or create a bridge to cross a gap.

The best real-world comparison for this type of art is the art at Burning Man. They’re mostly made of wood, which we shouldn’t restrict ourselves to, and they’re on flat ground, which we won’t be guaranteed, but they generally are large and visible from a distance, and explorable structures that you can go inside. Here are a few examples.

![image](https://user-images.githubusercontent.com/815310/220443225-2dec4cc6-59ce-456f-837d-17c4292f1261.png)
![image](https://user-images.githubusercontent.com/815310/220443290-abfe1e97-19e2-432a-a2c1-ba3ea809f319.png)
![image](https://user-images.githubusercontent.com/815310/220443333-442d4931-975a-4754-8752-6a74d674fdb9.png)

# The process
We do an initial playtest where you play the game while I watch on Discord stream. You learn about the game.
Decide what kind of art you’ll want to build. You’re welcome to discuss it with me.
Send me a proposal, a very short (1 paragraph) document with a few sketches, including an approximate budget.
If it looks good I approve it and we identify an initial set of features that you need to get started.
Every so often after new features come in and you have built some stuff we meet again over Discord stream to talk about how the build is going, and we identify new useful features.
Once the art is complete and in a publicly released version of the game, you post about it to your social media, including links to the Outpost Steam store page.

If either of us for some reason decides to stop or cancel the commission at any time I’ll pay out for your time spent so far and we’ll go our separate ways. Whether and how you are included in the game’s credits in this case is up to you. I hope this doesn’t happen, but I include this sentence here just so we both know how that’ll work.

# New block types I’m considering
This stair block can allow players to walk up the stairs without having to jump. Each section of stair would have to have a little riser unless I can think of a way to get rid of that.

![image](https://user-images.githubusercontent.com/815310/220443137-20f3a54e-e3f8-46f1-abd1-aebb395f3355.png)


# Cheats to help you build faster

1. Start the game in dev mode with cheats on by using these advanced launch options
![image](https://user-images.githubusercontent.com/815310/220443392-545f511e-aa36-4a01-8421-aac9f9e7b64f.png)

2. When you start the game there will be all this stuff covering your screen. Press ~ to make it go away. Then continue your game like normal. (The key to the left of 1 and below Escape)
![image](https://user-images.githubusercontent.com/815310/220443837-2fbbeec2-0753-4ea6-ae16-a9d58dee6fad.png)

3. When you're in the game press ~ to bring up the console.  Click the "Select local player" button.
![image](https://user-images.githubusercontent.com/815310/220443909-22cbd357-e878-4408-901b-9efed6adf51c.png)

4. Click the Entity tab, expand "Outpost::PlayerComponent" and then click "Select" next to "Egg 0"
![image](https://user-images.githubusercontent.com/815310/220443958-a976dd38-1b9d-43a3-8f3e-82ae3beb8495.png)

5. Now expand "Outpost::InventoryComponent" and it will show you everything in your inventory. You can type a new number or press the plus button to give yourself as much flux/brush/petrite as you like.
![image](https://user-images.githubusercontent.com/815310/220444001-3296ab8a-377b-4afa-971c-c980a0e38bd4.png)

6. You can control the day/night cycle with this slider
![image](https://user-images.githubusercontent.com/815310/220444048-a21d6bf2-04f7-404f-ac69-047b23391c05.png)

7. You can change movement speed and whether or not you fall if you go too high with these options. -1 means “no override” and it is an exponential scale, meaning 3 is 10 times faster than 2, 4 is 10 times faster than 3, and so on. 
![image](https://user-images.githubusercontent.com/815310/220444092-8a173468-9383-4480-a4cd-8d419e96ba14.png)


