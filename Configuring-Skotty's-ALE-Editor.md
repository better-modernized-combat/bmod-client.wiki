## Overview

This page details setting up and basic usage of the GUI effect editor created by Skotty.

### Setting Up

* The editor can currently be downloaded [here](https://cdn.discordapp.com/attachments/638985274122174464/1122604422980173854/ALE_Editor_4.2.zip?ex=65bfe0d7&is=65ad6bd7&hm=719affb311f0e2ae4cfb4685e82888afbfab0dd78aee257839e38cd0ab70997a&). Unzip it and run the executable file that's included.
* The first thing you'll need to do is to load textures. If you don't do this, any effects you create will simply have squares in place of textures. Hit the 'Textures' button in the top left and then 'Select Textures'. Navigate to `bmod-client\mod-assets\DATA\FX` and select all of the TXM files you can see in here and hit okay. You'll need to do this each time you start the editor.
* At this point you'll want to either create a new effect or open an existing one. This can be done using the 'File' dialogue in the top left menu. Our effect files are located in `bmod-client\mod-assets\DATA\BMOD\FX`. If you want to view an exiting one.
* If you want to create an effect from scratch (preferable), you will need to press `Ctrl + A` to add a new effect, double click on your newly created effect, add a new emitter and appearance by right clicking on the Node Library on the left, and then drag them into. The middle 'nodes' section to the right of the big node library window. You should end up with something like this:

![image](https://github.com/better-modernized-combat/bmod-client/assets/12358715/beb28a67-5736-4d5c-9026-b1af42196764)

Please note that appearances must be 'attached' to emitters and cannot exist on their own, so should be dragged _onto_ an emitter node. At this point you're ready to start making your effect.

### Basic Use

* If you've followed the above guide, you'll notice that the newly created effect won't do anything at all when you hit preview. This is because the default lifetime of the emitter (The thing that emits appearances) is set to zero. Let's fix that. Double click on 'New Sphere Emitter', find the 'Life Span' field and set this to 5. If you hit play now, you should be able to see that our effect now emits particles for 5 seconds:

![image](https://github.com/better-modernized-combat/bmod-client/assets/12358715/d2ef7ef2-fdc1-4767-a2fa-5ffdc8292da1)

* Next, we'll want to get rid of these odd-looking squares. Double click on 'New Basic Appearance' until you find 'Texture Name' and enter `small-flare`. This texture is one we loaded earlier when we initialized the program. A full list of default texture names can be found further down in this guide. Refreshing the effect preview should now show that our effect is using a soft flare texture instead of the harsh square.

![image](https://github.com/better-modernized-combat/bmod-client/assets/12358715/9ee40ebc-4142-4f0f-83b3-e6a6a18a621f)

* You'll notice that the particles are just popping out of existence when they hit the end of their lifetime. Let's fix that before letting you loose: Scroll up in your 'New Basic Appearance', find the 'Alpha' field. We're going to add a time-based key here: Hit the little menu to the right of where it says `1.0` under alpha and hit 'Clone'. Set the second key to have 'Time' as `1.0` and 'Value' as `0.0`. This will tell the effect to fade the Alpha of each particle to 0 by the time it reaches 100% of the lifespan, meaning it fades out before vanishing.

![image](https://github.com/better-modernized-combat/bmod-client/assets/12358715/739dae2d-d08f-4433-b3eb-f7c1dd6fb10f)


#### Emitter and Appearance Types

#### Fields
I'm just going to cover fields for the sphere emitter and basic appearance here, but there are variations for other emitter and appearance types. Many of these are shared between types:

#### Caveats