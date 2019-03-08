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

Change password for debian account:

    $ passwd

Change to root:

    $ sudo -s

Allow root ssh login:

    $ vi /etc/ssh/sshd_config

Uncomment:

    PermitRootLogin prohibit-password

Add SSH key to root account:

    $ ssh-keygen

(press return through prompts)

    $ vim .ssh/authorized_keys
    $ chmod 600 .ssh/authorized_keys

Connect BeagleBone to wifi.  If using a USB wifi adapter (with a beagleboard-x15, need to do this step after reboot).

    $ connmanctl
    connmanctl> scan wifi
    connmanctl> services
    connmanctl> agent on
    connmanctl> connect <network>
    connmanctl> quit

Resize filesystem:

    $ /opt/scripts/tools/grow_partition.sh

Change hostname and reboot

    vi /etc/hostname
    vi /etc/hosts
    reboot

Now Ansible can be used to provision.
