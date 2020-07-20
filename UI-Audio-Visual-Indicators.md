When at full hp/sanity and no aggro, the UI is very very bare. At most, perhaps, is the icon indicator of what you're holding. When your screen is flooded with various effects, they are there only while a temporary status is impacting you, and fade naturally away once returning to full status.


### Health/Sanity

There is no HP bar, instead, the beating of a heart is your HP indicator. It beats faster the closer you are to death/insanity. A visual indicator could be veins on the edge of the screen, pulsing with the sound, using a shader effect to control transparency and intensity. Increase speed along with the heart beat sound track, volume, etc pitch up as things get more intense (or play the loop faster). getting more intense the closer you are to death. You regenerate health at two different speeds when low, based on amount lost, and aggro status. Let's say, when at 9 HP the heart beat and sound is barely audible/visual, but the animation is enough to let them know it may be wise to rest a moment. On death, your screen fades to black and you are returned to the last save state, which is typically your last transition/teleport.

- MaxHP: 10 for time being.
- 1hp/6sec when > 50% max hp out of combat, 30s to get max hp (+5 hp) 
- 2hp/6sec when <= 50% max hp out of combat, 24s to get to 50% hp (+4 hp), another 30 to fully recover (total time from 1 hp: 54 seconds)
- 0hp/6sec when > 50% max hp in combat, no regen
- 1hp/6sec when <= 50% hp in combat, 48s to get to 50% hp (+4 hp).

### Aggro Meter

Monsters on average have a 30m frontal cone aggro radius

Players get two indicators, an audio cue and a visual cue.
First is a visual cue is only used when a monster is about to aggro or is aggrod and is behind the player's line of sight. The indicator is eyes on the bottom right and bottom left sides of the screen, shifted up about 30 pixels, above the ammo indicator etc. These eyes are not very visible, but what they announce is that a monster is about to aggro you on a blind side. They also will be more opaque once a monster is aggro'd and chasing you.. though it does not have any distance indicator.. it just gives you a hint if they're more to the right, or left of you. if the monster shifts from left to right, add a delay before the indicator moves sides, so it isn't so much a compass, but instead a warning system like the hairs on your ears going up.

Second is an audio cue: heavy breathing. This is the character telling the player something is not good. The heavy breathing only happens when a monster is KoS (potentially aggro if they move nearer) and the monster is in line of sight of the player. This audio will be rather quiet, a background sound, and will play any time the player faces a monster (with a delay going away if aggro'd, slowly fading away). The goal with this is to have a 'con' system to let a player know if something will attack immediately or not.

### Inventory

Instead of an inventory, we can use an active held item indicator on the bottom right. This is simply an icon of the weapon with a basic badge-like border, an ammo count on the icon if applicable. Any item with an interaction or puzzle goes in this window, meaning you can equip and "attack" a puzzle with it, to activate the solve/etc. By default, mouse scroll/number keys will map to this, and perhaps select on gamepad?

### E - interact

E and the gneeric "do" key on the gamepad will exist. When you get up closer to interactable objects, such as a trap door, a horse, or even something to hear the player talk about it, you press this button. This is also how you pick up notes, ammo, and weapons.


### Mob effect indicators

Certain monsters will have status effects that will impact the player. One could be that the ghost/spectres will shackle a player, making their movement hindered based on the distance they are to the ghost. The closer they are, the harder it is to run away. This is put on the player while the ghost has LoS on them, so taking a corner can break the shackles. The shackles can be seen from any angle, there is a foggy black cloud on the bottom of your screen emitting when this snare is in effect. Entire bottom half of screen.