# A detailed guide to the mechanics of the Soviet Era 2 modification blocks.
### **Attention!**

The manual is dynamic and will be updated. After updating the mod, always look in to check if something new has appeared here.
Have fun exploring!



***
### Panel blocks
The first mechanic that causes a lot of questions and misunderstandings among players is the mechanics of lining up panels. Compared to version 1.12.2, it has been modified and has become lighter.
Immediately answering the question: why was there no automatic connection of blocks, why all these difficulties? - For custom construction of panels of all shapes and sizes.
Panel blocks are a custom multi-block structure designed for use in buildings where it is necessary to simulate panel construction. With mass standard construction, it is impossible to build these panels manually every time: it is assumed that with such construction you will use WorldEdit or similar mod editors of the world.
There are three types of panel blocks: corner, edge and central. The central unit is the simplest and does not require special explanations.

_The edge block is always placed with a seam to the side you clicked on._
_The corner block rotates to the cardinal directions like an oven, but when placed on the sides of the block, the half that was clicked on is taken into account - the upper or lower one. It depends on whether the angle is directed up or down. In this case, the angle with the seam will always be directed away from you._

So, the stages of building a 3x3 panel:

1) Select three panel blocks and one auxiliary block (any one, in my case, a stone).
2) Place the auxiliary blocks according to the dimensions of your panel.
3) By clicking on the bottom of the auxiliary block, place the blocks of the lower corners of the panel.
4) By clicking on the top of the central block, place the edge block.
5) Extend the auxiliary blocks two blocks up.
6) Arrange the edge blocks similarly
7) By clicking on the top of the auxiliary blocks, set the upper corners of the panel
8) Having placed the auxiliary block above the last piece of the panel, install the edge block seam up.
9) Install the central panel unit

Cool! The panel is ready! Now you can copy it and build panel houses and factories!

![Create Panel](https://i.ibb.co/L6D6WkB/2023-03-13-16-40-44.png)

### Turnstile
The turnstile block is a block having three states. The turnstile block is asymmetric, which means its location is set not only taking into account the direction of the player's gaze, but also taking into account which half of the block was clicked. Here, the placement mechanics are similar to a door. Closer to the left is the left version, to the right is the right one.

![](https://i.ibb.co/wztSvfv/2023-03-13-16-46-50.png)

By default, the turnstile block is turned off - the state is off and there is no way to interact with it. If you send a redstone signal to it, the turnstile will change its state to powered. You can tell by the red light that comes on.

![](https://i.ibb.co/s64SZmz/2023-03-13-16-50-05.png)

Now you can interact with the turnstile unit by opening or closing it. When opened, a green light will light up and the barrier will drop down, making it possible to pass through it. This is the "open" state

![](https://i.ibb.co/2d84LWp/2023-03-13-16-51-31.png)

### Blocks oriented by axes and cardinal directions
The game contains blocks using atypical placement mechanics for vanilla minecraft. There are two of them: a two-axis block and a four-axis block.
The two-axis block is installed on the side on which the click was made, while when installed on the lower or upper part of the block - taking into account the direction of the player's gaze - the X and Z axes. Such blocks include a tubing block, longitudinal lamps, a laboratory filter block, a slate roof and others.

![](https://i.ibb.co/hmQ97Y0/2023-03-13-17-01-07.png)

Four-axis blocks are currently represented only by blocks of window grids.

![](https://i.ibb.co/8dRHh3m/2023-03-13-17-03-38.png)

### Doors
There are several types of doors in the game, and some of them have unique and interesting opening mechanics. Four of them - Laboratory, Steel, Wooden and Aluminum - are ordinary doors that can be locked when the PC clicks on them with a key. A locked door can only be unlocked by repeated PCM with the key in hand, or broken. You cannot open a locked door with your hand.

![](https://i.ibb.co/QmrhwmX/2023-03-13-17-08-58.png)

The latticed door stands a little apart. It was specially created for convenient and beautiful interaction with blocks of Rusty bars. Apart from the fact that it is installed in the center of the block, and not on the edge like the others, and a folding-sliding structure, it is no different from the others.

![](https://i.ibb.co/tcHdJCx/2023-03-13-17-11-31.png)

Next are two doors with different mechanics: a hermetic door and an Airlock door.
The Hermodoor also has the ability to be blocked, but this is done in slightly different ways.
With a right click with a monkey wrench in your hand, you can switch the lock of the German Door from either side. However, you can also switch the door lock without an adjustable wrench, but for this you need to hold down the Shift (in a squat) and press the PCM on the inside of the door (where the steering wheel is). Otherwise, it is an ordinary door.

![](https://i.ibb.co/vBWZY8j/2023-03-13-17-14-45.png)

The airlock door also has some different mechanics. Firstly, it is possible to pass through it only in a squat. To switch the lock of the Airlock door, install the Airlock Door Block Controller next to it, supply redstone power to it and then turn the steering wheel of the Controller. This way you can switch the lock of the Airlock door and then open it.

![](https://i.ibb.co/BrY0SGn/2023-03-13-17-20-48.png)

### Lamps
The lamps in Soviet Era 2 have some special features. In addition to the possibility of placing blocks on all sides, taking into account the axes, they can also shine, and with different intensity depending on the level of the redstone signal. In addition, there is a lamp puller item with which you can remove the lamps. You can insert the lamps by simply clicking on the empty casing with the PCM, holding the lamps in your hand. This mechanic is intended for future updates, when it will be necessary to use these lamps for installation in the dungeons, because they will not be possible to craft.

![](https://i.ibb.co/3Bmpd3y/2023-03-14-00-08-30.png)

The signal strength from 1 to 4 gives 1 light level, the weakest. From 12 to 15 - level 4, the brightest. Of course, the intermediate two levels are interpolated.

![](https://i.ibb.co/zPvHP5L/2022-11-03-08-43-05.png)

### Windows
When an arrow-type entity is hit, it is a flying entity. When hit by a window, it breaks and becomes bulletproof. In addition, it is possible to pass through broken windows where there are no partitions. With the help of additional mods like Smart Moving, it is also possible to get into broken windows that have one block (aluminum frames - the second on the left) or one and a half (the first on the left are Steel windows).

![](https://i.ibb.co/ftw0x3Z/2023-03-14-00-39-41.png)
![](https://i.ibb.co/hRZ7B9y/2023-03-14-00-40-11.png)

### Perimeter protection systems
### Barbed wire
The mod has several blocks available that really have useful functionality in the form of the possibility of constructing security systems from them.
The simplest ones are two types of barbed wire, egoza and ordinary. Upon contact with it, the player gets stuck in the same way as in a spider's web, but still takes damage.

![](https://i.ibb.co/1Qm6X1w/2023-03-14-00-46-26.png)

### Directional motion sensor
Another block for the construction of a perimeter security system. It must be activated with a redstone signal, after which it will turn on. When the motion sensor is turned on, you can adjust the PCM according to it - select the sensitivity. Sensitivity - how many blocks the block sees in front of it. There are four sensitivity levels: 0 - directly within the boundaries of the block where the sensor stands, 1 - one block in front of it, 2 - three blocks in front of the sensor and 3 - six blocks in front of the sensor. When an entity enters this line, the sensor is triggered and emits a redstone signal, as well as a squeak.

![](https://i.ibb.co/PQMNWDD/2023-03-14-00-53-22.png)
![](https://i.ibb.co/4dMK1bt/2023-03-14-00-54-51.png)

### A stretched wire under tension
Another useful block is a live wire stretched over insulators. There are two types: double and single. When a redstone signal is applied to at least one block of the connected block chain, they all change their state to active. A player who interacts with a live wire collision will receive quite significant damage (electric shock). It is also impossible to break a live wire: if you try to destroy it with a pickaxe or other tool, you will be electrocuted, and the action will be reset. Thus, the player will need to find a power source to disable the perimeter, after which the wire can be destroyed and passed.

![](https://i.ibb.co/HtFjQ1B/2023-03-14-01-04-04.png)

### Contact signal wire
Security alarm system. Does not require redstone activation. If any living entity (zombies, players, cows, etc.) gets into the collision block, all blocks in the chain will activate and study the redstone signal.

![](https://i.ibb.co/JRy6Mph/2023-03-14-00-49-08.png)
![](https://i.ibb.co/vjs4kQr/2023-03-14-00-49-16.png)

### Diesel generator
A diesel generator is a very poorly made FE energy generator powered by fuel cans. To be able to launch it, it is necessary to assemble the three-part structure in the right way. In addition to FE energy, the diesel generator from its part of the Electric Generator emits a redstone signal.

![](https://i.ibb.co/19xTqRQ/2022-10-29-23-29-54.png)

### Other mechanics
There are also some blocks that are activated by the redstone signal. For example, these are computers or information boards:

![](https://i.ibb.co/s6ksNFf/2023-03-14-00-35-25.png)

Different blocks have storage mechanics

![](https://i.ibb.co/8YC2bG7/2023-03-14-01-17-44.png)
![](https://i.ibb.co/m8FfF46/2023-03-14-01-17-53.png)

Power cables conduct redstone

![](https://i.ibb.co/MVfKqXv/2023-03-14-01-19-40.png)

You can sit on chairs and a toilet bowl

![](https://i.ibb.co/rZg8G99/2023-03-14-01-20-46.png)

The siren is activated by a redstone signal. Using the siren unit, you can switch the type of signal for the corresponding alarm.

![](https://i.ibb.co/L6P6W4m/2023-03-14-01-21-58.png)

### The signature "Has options"
This inscription indicates that this block has other versions: a slightly modified model or texture. To switch options, it is necessary to use the Soviet Era contribution: Items to take a Variator and click on the switch options


### Extended slab blocks
In the next build, an interesting idea came from the subscriber about the possibility of making semi-blocks more convenient. Thus, the semi-blocks in the modification are now placed according to the side on which the click was made, which allows them to be located not only from above or below, but also on either side of the block, making it possible to form semi-block walls.

![](https://i.ibb.co/g6DvXjr/2024-06-09-04-02-58.png)

### Multi-block construction
Many blocks in fashion are originally conceived multi-block modular structures, the construction of which was originally intended together. One of the first such designs was a Particle Accelerator. It includes blocks of magnetic rings, as well as the system unit, monitor, control and computing blocks of the Accelerator. In the future, in addition to the accelerator, such structures became the Control Panels and Fume Hoods you had previously seen, as well as Transformer blocks, a Block control panel and an Electron microscope. Below you can see the original example.

![](https://i.ibb.co/0BjCTF9/2024-06-09-04-11-21.png)
![](https://i.ibb.co/PzPFXHk/2024-06-09-04-11-26.png)
![](https://i.ibb.co/pdSJYkh/2024-06-09-04-16-46.png)

### Rusty frame
One of the unique building blocks of the modification. The rusty frame allows you to create a block with absolutely any textures of any solid blocks on all six sides, whether they are mod blocks, vanilla blocks or any other mod at all. For example, concrete on top, brick on the outside, wallpaper on the inside. An indispensable block for builders!

![](https://i.ibb.co/MND9ZK2/2024-06-09-04-21-24.png)
![](https://i.ibb.co/mvYcrDt/2024-06-09-04-24-06.png)

### Steel pylons
The most recent block with connection mechanics added at the moment. It allows you to create high-quality structural and supporting metal structures. It connects to each other in almost any position, with some exceptions.

![](https://i.ibb.co/PZmxtK3/2024-06-01-19-36-40.png)

This concludes this version of the manual on block mechanics. Thank you for your attention.

_Sincerely, the developer of Soviet Era 2, Tesmio (Max)._