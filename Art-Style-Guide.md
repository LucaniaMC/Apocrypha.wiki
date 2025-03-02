# Pixel Resolution

Resolution: 320 x 180 pixels, fixed size and ratio

Pixel per unit: 8 pixels

Prioritize pixel consistency. No vector or high-res blended assets. 

Avoid rotations as much as possible. Pixelate effects and rotations.

Reference Style:
* Celeste (Overall art direction, pixel resolution, shading, and animation principles)
* Insignia & Isadora's Edge (Detailed open environment, creature design, color and shading style)

# General

Full RGB Color, no artificial restrictions on colors.

Shading
* Flat shading, no gradients, dithering, or anti-aliasing. Uses small, well-defined pixel clusters rather than single-pixel details.
* Shadows can merge with outlines for a stronger silhouette.
* Shadow areas have fewer details than lit areas.
* Shading should have hue shifts from the base color.
* Small characters and body parts should only have 1 shade for each color.

Outlining:
* Characters have single-color outlines.
* Objects and environment may or may not have outlines, depending on layer and importance (see Environment section).

# Character Design

All characters are anthropomorphic animals on a spectrum from human-like with animal features such as ears and tails, to fully quadrupedal animals.

Characters usually have hair and fur. More human-like characters have more distinction between hair and fur.

Minimal facial features for in-game sprites:
* No eyes on characters, except for glowing eyes. 
* Shadow areas on face indicate where eyes should be.
* Helmets/masks can have parts resembling eyes.
* Larger characters can have visible mouth and/or nose.
* Characters' mouth might not be visible when idle, but visible during aminations such as talking.

Mode details for large UI portraits:
* Mouth and nose (if applicable) should be visible at all times.
* No eyes.

# Animation Principles

Fluid, smooth, but also clean, easy to follow in combat and action sequences. 

Squash & stretch:
* Moderate usage, primarily for large motions such as jumps and impacts.

Subpixel Animation:
* Encouraged for smoother movements, especially for small movements.
* Reduced (or not at all) on faces and other points of focus to maintain clarity.

Smear Frames:
* Can be used for large or intense movements.

Frame Rate:
* Varies for best results, rather than strictly following a set frames per seconds.

Attacks:
* Attack animations should be immediate, no in-between frames.
* White trails indicate attack range and motion, ensuring hitboxes are visually clear.

Anticipation:
* Enemy attacks should always have visually distinct wind-ups to telegraph danger.
* Player attacks are usually immediate, with at most 1 frame of wind-up.
* Slower weapons may have longer wind-ups, adding weight and impact to attacks.

Hit Effects:

When hit, characters briefly flash to provide feedback.
* Player flashes red when taking damage.
* Enemies flash white when hit.
* Larger enemies have weaker flashes to avoid excessive visual noise (thanks Smash).

A hit FX is also played on top of attacked enemies. 

Hit Pause:
* When the player gets hit, the game briefly freezes to allow time for reaction.
* Not applied to player attacks to keep combat fast and responsive.

# Tilesets

Tile Size: 8×8 pixels, often blended together to form larger, seamless structures.

Variations: Each tile should have 1–3 alternate versions for variety.

Seamless connective textures.

Shadow areas should be outlined. Light areas can lack outlines for contrast.

Lighter on the edges, and darker in the middle.
* Outer layers: Most amount of details
* Second layers: Less detail or no detail, transition between outer and inner layers.
* Inner layers: no details at all.

# Environment

Environmental elements are freeform and do not strictly follow the tileset grid.

Foregrounds have higher contrast, while backgrounds fade into atmospheric perspective.

Backgrounds lean toward simplified realism.

Multiple layers of parallax scrolling to provide depth.

Outlines:
* Foreground objects may have outlines depending on depth and importance.
* Background elements can have less to no outline, fade into the background.

# UI

Pixel Art Deco: 
* Minimalistic, geometric, clean, and elegant.
* Use flat colors and straight lines. Avoid excessive gradients and curves.

Reference Materials:
* https://piposchpatz.itch.io/ui-borders-art-deco-pixel-art
* https://www.gameuidatabase.com/gameData.php?id=1222

# Typography

Small pixel font, consistent with the game's pixel resolution.