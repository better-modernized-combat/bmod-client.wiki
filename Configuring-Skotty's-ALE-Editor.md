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

### Unused Fields