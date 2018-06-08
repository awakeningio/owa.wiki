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

## BeagleBone Black Wireless Setup
Installed `bone-debian-9.3-iot-armhf-2018-03-05-4gb.img.xz` (apparently no GUI means IOT now).

Join BeagleBone-XXXX network.

SSH to BeagleBone:

    $ ssh debian@192.168.8.1

password: temppwd

Change password:

    $ passwd

Change sudo to allow no password:

    $ sudo -s
    $ vi /etc/sudoers.d/admin

Change line to:

    %admin  ALL=(ALL) NOPASSWD:ALL

Connect BeagleBone to wifi

    $ connmanctl
    connmanctl> scan wifi
    connmanctl> services
    connmanctl> agent on
    connmanctl> connect <network>
    ...

Resize filesystem:

    $ /opt/scripts/tools/grow_partition.sh

Change hostname and reboot

    vi /etc/hostname
    vi /etc/hosts
    reboot

From local machine, add SSH key to `debian` user at the new hostname:

    $ ssh-copy-id debian@<new host>

SSH should work with no password:

    $ ssh debian@<new host>

And now Ansible can be used to provision.
