Currently, this wiki page covers the state of Ok Zoomer's settings as of The Checkpoint Update.

## Configuration

This mod can be configured through three ways:
- Through Video Settings if [Sodium](https://modrinth.com/mod/sodium) is installed
- Through Mod Menu, on Ok Zoomer's entry
- Through the `/ok_zoomer` client command

It is separated in many categories, as it follows:

***

## Zoom Transitions

### Start and End Transitions

Determines how the zoom should transition between its on and off states.

There are currently six options:
- **Instant** will immediately transition between its on and off states.
- **Linear** will linearly transition between its on and off states.
- **Smooth** will smoothly transition between its on and off states using the game's smooth curve.
- **Sine** will smoothly transition between its on and off states using a sine curve.
- **Balanced** will smoothly transition between its on and off states using cubic interpolation, balancing between linearity and smoothness.
- **Spring** will bouncily transition between its on and off states. Avoid using it too often especially if you can get motion sick!

### Start and End Transition Ticks

Controls how long the transition should last for. 20 ticks is equal to 1 second.

### Invert Start and/or End Transitions

Inverts the transition's curve.

## Appearance

### Persistent Interface

By default, the user interface is zoomed out alongside the camera. If this is undesirable, you can enable this option in order to retain the interface.

### Hide Crosshair

Hides the crosshair while zooming.

If disabled, the crosshair will always be persistent regardless of whether "Persistent Interface" is enabled or not.

### Reduce View Bobbing

Reduces the view bobbing by the current amount of zoom.

This lowers the intensity of view bobbing in a relative way while zooming in. If you are using a laptop or tend to get motion sick, always keep this feature on.

### Zoom Hands

By default, hands will be zoomed alongside everything else. By disabling this option, hand zooming won't happen anymore.

### Zoom Overlay

If enabled, an overlay will appear while zooming.

There are three options:
- **Off** disables the zoom overlay.
- **Vignette** uses a custom vignette as the zoom overlay.
- **Spyglass** uses the spyglass overlay as the zoom one.

The **Vignette** overlay's texture can be found at `assets/ok_zoomer/textures/misc/zoom_overlay.png`.

### Smart Occlusion

Improves performance while zoomed in by making the game avoid rendering unnecessary parts of the world that cannot be seen while zooming.

### See Distant Entities

Allows for seeing mobs and block entities (such as chests, barrels, command blocks, etc.) from a greater distance than the one defined on the game's "Entity Distance" option while zooming.

In order to offset the potential minor hit on performance, it is recommended that "Smart Occlusion" is enabled alongside this feature. 

## Controls

### Cinematic Camera

Uses the game's cinematic camera while zooming.

### Cinematic Camera Speed

This slider allows for modifying the speed of the cinematic camera used while zooming.

### Reduce Sensitivity

Reduces the mouse sensitivity by the current amount of zoom.

This helps control your look direction the further you zoom in at the cost of not being able to look around as much as you could without zoom.

### Sensitivity Scale

Changes the scale of mouse sensitivity while zooming.

### Zoom Mode

Determines how the zoom key should work.

There are three options available:
- **Hold** will make the zoom require the holding of the zoom key to work.
- **Toggle** will make the zoom key toggle the zoom.
- **Persistent** will keep the zoom always active, with the zoom key being used for zoom scrolling.

Note that the **Persistent** option needs extra configuration for optimal usage. Use the **Persistent** preset if you wish to use it hassle-free.

### Spyglass Sounds

Adds the spyglass's sounds effects on alternating zoom.

### Extra Key Binds

Adds zoom manipulation keys along with the zoom key. These will be unbound by default, so don't forget to bind them!

Due to game limitations, a game restart will be required in order to apply changes.

### Spyglass Mode

Ties the zoom to the spyglass item in different ways.

There are four different options:
- **Off** won't tie the spyglass to the zoom at all
- **Require Item** will make the zoom require a spyglass in order to work.
- **Replace Zoom** will replace the zoom but won't require a spyglass in order to work.
- **Both** will turn zooming into a complete replacement of spyglass zoom.

This feature is purely client-only as of 1.20.1. The item needed in order to zoom can be determined by the `ok_zoomer:zoom_dependencies` item tag.

## Zoom Scrolling

### Zoom Scrolling

Allows to increase or decrease the zoom by scrolling with the mouse wheel.

Specific details can be configured at this section.

### Reset Zoom with Mouse

Allows resetting the zoom with the middle mouse button.

This option is relevant with zoom scrolling enabled.

### Scroll Sounds

Adds sound effects on zoom scrolling.

### Forget Zoom Divisor

Forget the current zoom divisor once zooming is finished.

### Transition

Determines how the zoom should transition between each scroll increment.

There are currently six options:
- **Instant** will immediately transition between each increment.
- **Linear** will linearly transition between each increment.
- **Smooth** will smoothly transition between each increment using the game's smooth curve.
- **Sine** will smoothly transition between each increment using a sine curve.
- **Balanced** will smoothly transition between each increment using cubic interpolation, balancing between linearity and smoothness.
- **Spring** will bouncily transition between each increment. Avoid using it too often especially if you can get motion sick!

### Transition Ticks

Controls how long the scroll transition should last for. 20 ticks is equal to 1 second.

### Scroll Base

Determines the number to be used on the exponential curve.

Let's say Scroll Base is set to 2 and Scroll Resolution is set to 1. This means:
- Scroll Step 0 will result into 1x zoom (a.k.a. no zoom).
- Scroll Step 1 will result into 2x zoom.
- Scroll Step 2 will result into 4x zoom.
- Scroll Step 3 will result into 8x zoom.

And so on.

If unsure, keep the value as 2.

### Scroll Resolution

Determines the resolution of zoom scrolling. This will effectively multiply the amount of scroll steps.

### Default Scroll Step

The default scroll step to use while zooming in.

### Scroll Step Limit

The maximum amount of scroll steps that the zoom may reach.

### Cinematic Multiplier

This is the multiplier used by the Multiplied Cinematic Camera.

## Tweaks

### Numeric Sliders

Uses sliders for numeric options instead of number inputs, trading number range for ease of configuration.

### Persistent Captions

For accessibility reasons, closed captions will be persisted even if Persistent Interfaces is disabled. In case you don't want that anyway, disable this option.

### Debug Scrolling

Displays debug information for exponential zoom scrolling. Currently this may help with configuring the zoom scrolling.

It is recommended to enable Persistent Interface while doing this.

### Print owo on Start

Prints a random owo in the console when the game starts.

As tradition goes, if you use a beta version of Ok Zoomer, this option will be enabled by default. It's how life works!