Out Of This World Advice is an interactive musical sculpture.  This wiki is for implementation details and notes.

## Environment Variables

    GUI_OSC_IN_PORT=8989
    GUI_OSC_OUT_PORT=8990
    GUI_HOST=localhost
    OWA_HOST=localhost
    SC_OSC_IN_PORT=8987
    SC_OSC_OUT_PORT=8988
    SOUNDS_DIRECTORY_PATH=/Users/colin/Projects/owa/sounds
    INPUT_ARDUINO_SERIALPORT=/dev/tty.usbmodem1421
    FADECANDY_HOST=owapi.local

## Light Animation Testing

    $ npm run test_lighting_animation

These methods use the [color](https://github.com/Qix-/color) library:

To set a pixel buffer all to the same color:

    setPixelsColors (pixels, color)

To set a single pixel:

    setPixelColors (pixels, i, color)

[TWEEN.js](https://github.com/tweenjs/tween.js/blob/master/docs/user_guide.md) is also available.
[TWEEN Easing Curves](http://tweenjs.github.io/tween.js/examples/03_graphs.html)

## Sequencers

### Level 6

* WideBass
    * Descending bass sound
    * Using `cs.fm.WideBass` synth in a Pbind
* Kick
* Hats
* Lead voice
    * maybe ping water drop?  include variations, push to switch ?
* Chimes
* textural clicks woosh ?
