Wikipedia: `Muzzle flash is the light — both visible and infrared — created by a muzzle blast, which is caused by the sudden release and expansion of high-temperature, high-pressure gases from the muzzle of a firearm during shooting.`

# Model Based
This method is more customisable, but is limited to the player that has shot the gun. Animation state is not passed to other players at the moment, and a proper system needs to be built to handle it. This is a possible expansion for the future, however.

## Setup / Configuration
You need to use a model extending from ModelFlash, you can use this template to convert a toolbox-exported model, but you will need to do this step by hand.

```Java
package com.flansmod.client.model.YOURPACKAGENAMEHERE;

import com.flansmod.client.model.ModelFlash;
import com.flansmod.client.tmt.ModelRendererTurbo;

public class ModelYOURMODELNAMEHERE extends ModelFlash
{
    public ModelYOURMODELNAMEHERE()
    {
        int textureX = 64; //The x-size of the texture
        int textureY = 16;	//The y-size of the texture

        // First number should always be 3, as this is how many animation 'frames' Flansmod is expecting. The second number is how many parts should be in each frame. Here, we're using 1 part in each frame.
        flashModel = new ModelRendererTurbo[3][1];

        // Copy and edit your TB-exported model so that each part is in flashModel - you need to add the flashModel[x][y] stuff and replace the model part that TB assigns.

        // [0][0] means flash frame 0, part 0 (Frame 1, Part 1) (Remember arrays start from 0! the 0th element is the first item in the array!
        flashModel[0][0] = new ModelRendererTurbo(this, 0, 0, textureX, textureY);
        flashModel[0][0].addBox(0F, 0F, 0F, 2, 2, 2);

        // [1][0] means flash frame 1, part 0 (Frame 2, Part 1)
        flashModel[1][0] = new ModelRendererTurbo(this, 0, 0, textureX, textureY);
        flashModel[1][0].addBox(0F, 0F, 0F, 5, 5, 5);

        // [2][0] is flash frame 1, part 0 (Frame 3, Part 1)
        flashModel[2][0] = new ModelRendererTurbo(this, 0, 0, textureX, textureY);
        flashModel[2][0].addBox(0F, 0F, 0F, 20, 2, 2);

        // You MUST define all three flash stages, otherwise the game will probably crash.
    }
}
```

Save this model to your models folder, you can then use it in your gun config, with an appropriate texture:
```
FlashModel YOURPACKAGENAME.YOURMODELNAME
FlashTexture YOURTEXTURENAME
```

Next, you need to setup the positions that the model will render at. You do this in your gun's java model, in the same part as other animation settings. You need to add the following lines:

```Java
muzzleFlashPoint = new Vector3f(0.8F, 0.8F, -1F);
defaultBarrelFlashPoint = new Vector3f(0.1F, 0.1F, 0.1F);
```

Change the values to those that you see fit. `muzzleFlashPoint` defines the 'base' point that the flash will appear at. 0,0,0 is the player's hand, and the units are blocks - divide all your values by 16F to get pixels.
`defaultBarrelFlashPoint` specifies an offset from muzzleFlashPoint to be used when there is no barrel attached - unless you're using a default barrel that is replaced when adding a barrel attachment, this should be set to 0,0,0. Otherwise, set this to the offset (in blocks) that your default barrel moves the point.

Barrel attachments can move the point at which the flash appears, or hide it completely.
To adjust the offset when this attachment is equipped, in the attachment's Java model, add this line:
```Java
attachmentFlashOffset = new Vector3f(1F, 2F, 3F);
```

To remove muzzle flash when a certain attachment is equipped, add this to your attachment's config file:
```
DisableMuzzleFlash true
```

## Logic

![Logic flow](https://i.ibb.co/Z13vz7q/image.png)

# Particle Based
The particle based muzzle flash system can be visible to all players. The logic for this is much more complex, see the logic diagram before attempting to configure.
## Logic

The logic flow can be seen in the screenshot below. Only paths that result in a muzzle flash to the current player are shown, any other paths are ignored.
![Logic Flow](https://i.ibb.co/ygc5KgH/image.png)

In words:

The shooter will see a muzzle flash if:
    ShowMuzzleFlashParticles is true (Default)
AND
    There is no attached barrel, OR the attached barrel does not disable muzzle flash
=> Other players will now see the particles. For the shooter to see the particles as well:

    The gun has no set flash model (So no flash model + particles)
AND
    The player is NOT in first person OR ShowMuzzleFlashParticlesFirstPerson is true (Default = false

## Setup / Configuration

