# Notes and Ideas for Infinity Desktop!
This is a place were we can gather our thoughts, ideas and things to do.

---

## Dynamic Idea List, in no particular order:
1. Get a list of all applications to be installed by default, i.e. Firefox, Libreoffice, etc
    1. Maybe provide several categories, like developer, home, office, sysadmin
1. Document what needs to be configured for window manager and applications to run correctly. For example services to be launched in rc.conf and locale and/or changes to login.conf, .xinitrc
1. Settle on default desktop.
    - SETTLED: [FVWM](https://www.fvwm.org/)
    - NOPE: [Openbox](http://openbox.org/wiki/Main_Page) as an option as primary desktop and default for ARM boards.
    - NOPE: [Mate](https://mate-desktop.org/) and [Gnome](https://www.gnome.org/) looks like a good option; however, everyone seems to be using Mate, which is not a bad thing.
    - NOPE: [Enlightenment](https://www.enlightenment.org/). This looks like a modern desktop but runs a little slow.
1. Document configuration of desktop, i.e. themes, taskbar, et al.
    - Note, if we go with slim, it will have to be compiled. Maybe create an _installable_ and submit for pkgsrc install?
    - gdm is pkgin ready, but will need to compare any advantages or disadvantages against slim.
1. Final step before adding stuff to the installer. Create an install script to setup the console.

## TODO
* The installer
  * Understand the NetBSD installer
  * Start with custom text-based installer, then after that works well, move to graphical
  * Add custom options and/or make some things a little more intuitive. i.e. After network config ask to input hostname and domain, or add to the final configure menu.

## Notes and Desires
* Provide some cool background wallpapers

## Things to consider
* Add fuse or drivers to allow mounting alter file systems
