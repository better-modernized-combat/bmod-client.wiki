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

* Finally, to make this effect actually work, we'll need to move the nodes around a bit in the 'Transforms' window in the bottom left of the screen. This determines how emitters and particles behave relative to their parent. Emitters almost always need to be attached to root, so drag our emitter onto root. We'll leave the appearance disconnected for now, meaning the effect will leave behind a trail of these particles as it moves.

![image](https://github.com/better-modernized-combat/bmod-client/assets/12358715/b5d4bc90-5708-4c39-a81b-c11c0d75f751)

* To get this effect into the game, we'll need to give the nodes and our effect unique names. If you have nodes with duplicate names, even across files, this will cause problems. I typically name nodes with a .emt suffix for emitters and a .app suffix for appearances. You shouldn't use spaces in the names. To generate the INI for this, you can simply right click on your effect in the top box and select 'VisEffect' to clipboard. It should generate something like this to paste into the effects INI:

```ini
[VisEffect]
nickname = bm_my_effect
alchemy = BMOD\FX\ENVIRONMENTAL\bm_test_effect.ale
effect_crc = 4220499241
textures = FX\sarma.txm
```

Paste this into the relevant effects file, and add an entry beneath it to link the VisEffect to an effect you can call ingame. Here you would call the `bm_fx_my_effect` entry to make it display somewhere. The `effect_type` impacts the render distance and maximum allowed lifetime of the effect. Here we've just picked the biggest one, which is normally fine to do:

```ini
[Effect]
nickname = bm_fx_my_effect
effect_type = EFT_EQUIP_ATTACHED_INSANELY_LARGE
vis_effect = bm_my_effect
```

You're more or less done! Play with the attributes of the emitters and appearances and see what you can make. It's possible to chain different node types together and make interesting effects with this flexible system. Mostly what you'll be doing is using a time key to change specific attributes of appearances and emitters over time, it's fairly straightforward!

#### Caveats

* When committing effects to the repository, remember to run the script at least once with `--ignore_utf` removed so the XML can be generated and uploaded.
* Be mindful of particle limits with really big effects. If we go over the limit, the game will cull particles early which looks weird and may cause performance issues.
* You can have multiple effects in a file. Good examples of this are vanilla guns. This is something we generally like to do.
* The editor isn't a finished product and has some bugs you might run into. If you have trouble, Skotty has a thread for the editor [here](https://the-starport.com/forums/topic/6094/ale-editor-alpha-4-2-release?_=1705908335222) toy can request support on.

### Emitter and Appearance Types

Below are listed basic descriptions for the different node types that can be used. I'm not covering fields or the miscellaneous nodes, but feel free to experiment.

#### Appearances
* **Basic** - A basic sprite appearance. This behaves more or less as expected and will look the same regardless of the viewing angle.
* **Beam** - A beam appearance, particles of this type will link together to form a line as they are emitted can can be used to make tails or trails.
* **Dust** - We generally don't use this, but this is used for dust 'fields' such as the visuals you see in asteroid fields and nebulae.
* **Mesh** - This is a cut feature, using this appearance will crash the game.
* **Oriented** - This particle will force-orient itself to the user, presenting the same face no matter the perspective.
* **Particle** - This particle is made up of other particles and can be used to create multi-staged effects like the Flak explosion.
* **Perp** - This particle can be set to a specific orientation. We have used this to create rings and spheres in BMOD before.
* **Rectangular** - Very similar to the basic appearance, except the particle shape can be stretched and manipulated.

#### Emitters
* **Cone** - Emits particles in a cone
* **Cube** - Creates and emits particles in a cube space
* **Dust Field** - Unclear on how this behaves, but it's used for the in-space dust effects
* **Sphere** - Emits particles in a sphere, by default, from a single point.

### Node and Emitter Fields
I'm just going to cover fields for the sphere emitter and basic appearance here, but there are variations for other emitter and appearance types. Many of these are shared between types. Some fields have been omitted here as I'm not confident how they work:

#### Basic Appearance

* Transform - Everything under this category relates to the positional offset of the particle as it's emitted.
* Life Span - This value does not work on appearance! Use 'Initial Life Span' on the emitter to set particle life span instead.
* Alpha - This affects the transparency of the particle.
* Rotation - This affects the rotation of the particle. This might not have an effect for certain appearance types.
* Size - This affects the visible size of the particle.
* Texture Frame - This is used when particle appearances have an animation and governs the speed at which it plays.
* Texture Name - This governs the basic texture used for the particle.

#### Sphere Emitter

* **Transform** - Everything under this category relates to the positional offset of the emitter.
* **Life Span** - The life span of the **emitter itself**.
* **Emit Count** - This is unused
* **Frequency** - The amount of particles emitted in a given frame. Higher number means more particles
* **Initial Life Span** - The life span of any particles produced by this emitter
* **Pressure** - The pressure at which particles are emitted. Higher numbers means higher velocity.
* **Max Radius** - The maximum radius at which particles can be created. This can be used in conjunction with min radius to create a sphere.
* **Min Radius** - The minimum radius at which particles can be created. This can be used in conjunction with max radius to create a sphere.

### Valid Default Texture List

This list assumes you're loading all the textures in `bmod-client\mod-assets\DATA\FX`:

* beam_1
* beam_4
* beam_5
* beam_6
* bllightning1
* bulb
* bulhit
* cilia
* code_beam
* debrisdust1
* debrisdust2
* distort
* dust1
* dyson_flare
* efxshadow
* FX_dust2
* FX_galaxy
* FX_galaxy2
* FX_galaxy3
* FX_rain1
* FX_rain2
* glow2
* glow2_ring
* glyph1
* glyph2
* glyph3
* glyph4
* glyph5
* glyph6
* hexagon
* hexagon2
* hurr64
* ice1
* ice2
* ice3
* ice_halo
* impact
* impact_0
* jumptube
* jumptube5
* kioncanlongspark
* kioncanring
* kionflare
* kionflare_0
* laser01
* lenscircle
* lenscircle2
* lensglow1
* LensGlowSpike
* libertynews
* lightbeam
* lightbeam2
* lightning256_0
* lightningaxm_0
* line
* lines2
* metal1
* metal2
* metal3
* metalbit
* micthu
* missilesmoke
* missilestar
* moon3
* moon4
* photon1
* planetflare
* plasmaring
* projectile2
* puff
* rain
* rain2
* rock1
* rock2
* scroll2
* scroll2
* scroll3
* shield01
* shine
* sidedistortion2
* small-flare
* small-flare-clear
* smokecard
* snow1
* snow2
* sparks1anim_0
* specialdist
* storm1
* storm2
* storm3
* storm4
* stripe_flare
* stripe_narrow
* suncircle
* sunglow
* waterdroplet
* xanti
* XP_HERM_0