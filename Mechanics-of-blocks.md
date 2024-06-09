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