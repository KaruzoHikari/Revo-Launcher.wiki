# Channel Animations
Wii Phone's key mechanic is the ability to create Wii-like channel animations, for both the icon (animation in main menu) and banner (animation when you open a channel).\
They can seem very confusing to use at first. However, you can read all about them here in order to create your own animations!

# Channel Animation editor
You can access the animation editor through the Wii button. In there, you can choose to edit existing Icon or Banner channel animations, or even create new ones!\
Feel free to check the pre-created ones in order to learn more about them.

When editing an animation, you can preview it by clicking "Preview" and then hitting the "Play" button.\
Hint! You can also preview any of the animations in the animation list by holding their title.

# Animation types
## Icon animations
The icon animations are smaller than the banner animations, so it's okay if you use lower-quality images.

When editing an Icon animation, you'll find that they have a "Loop duration" box. This is because all Icon animations loop, so make sure your images return to the initial state by the end of the loop!

## Banner animations
Banner animations usually take the whole phone screen, and play a sound when they're first executed.

Here you'll find a confusing option: "Should cache textures?". It's set to "true" by default, but if you're working with *really* high quality textures, or way too many textures, you might want to uncheck that (in order to prevent slower phones from crashing)

# Animated Images
Every channel animation is formed from various images that perform different animations.

If you click "Edit images" and scroll down, you'll find both "Add Image" and "Add App Icon".\
They behave the same, but the App Icon will use as image whatever app's icon is linked to your channel (so you can create generic animations that will look different with each linked app, like the default ones!)

Here, you will find various fields:
- Image
    - The image used for this Animated Image. Format is expected to be `.png`
- Initial position, scale and rotation
    - It defines those initial values when the image appears in the animation (aka, when the start time is reached)
    - _Note: The app's camera is ortographic, which means the XY rotations won't change the look very much (it'll look like the image is squished, rather than rotated). The Z rotation will work as expected, though._
- Layer
    - The layer defines in which order all the animated images are gonna be drawn. Lower layers will push items to the background, while higher layers are gonna be pushed towards the foreground
    - Keep in mind this doesn't change the scale or position of the images, only the order they're drawn in
    - Negative layer values are allowed
- Initial color
    - The color the image will be tinted with. It works like a filter, so white == image is unchanged.
- Start and End time
    - These 2 important values specify *when* in the timeline the image is gonna appear.
        - Start time: 0 means it appears right when the animation starts, higher values makes the image appear later
        - End time: -1 means the image never disappears once it has spawned. Otherwise, specify a value (higher than the start time) for it to disappear 

And finally, you have the  