Out Of This World Advice is an interactive musical sculpture.  This wiki is for implementation details and notes.

## Environment Variables

See [owa_env.j2](https://github.com/awakeningio/owa/blob/master/ansible/roles/owa/templates/owa_env.j2) for an up to date list.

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
    * impulsive
* Chimes
* textural clicks woosh ?
