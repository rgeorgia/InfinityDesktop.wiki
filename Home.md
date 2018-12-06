# Welcome to the **OS108** wiki!
This is a place were we can gather our thoughts, ideas and set a "north star."

***

## Road Map Notes (ya gotta start somewhere):
1. Get a list of all applications to be installed by default, i.e. Firefox, Libreoffice, etc
    1. Maybe provide several categories, like developer, home, office, sysadmin
1. Document what needs to be configured for window manager and applications to run correctly. For example services to be launched in rc.conf and locale and/or changes to login.conf, .xinitrc
1. Settle on default desktop.
    1. [Enlightenment](https://www.enlightenment.org/). This looks like a modern desktop
    1. [Openbox](http://openbox.org/wiki/Main_Page) as an option
1. Document configuration of desktop, i.e. themes, taskbar, et al.
    1. Note, if we go with slim, it will have to be compiled. Maybe create an installable and submit for pkgsrc install?
1. Final step before adding stuff to the installer. Create an install script to setup the console.

## TODO
* The installer
  * Understand the NetBSD installer
  * Start with custom text-based installer, then after that works well, move to graphical
  * Add custom options and/or make some things a little more intuitive. i.e. After network config ask to input hostname and domain, or add to the final configure menu.

## Notes and Desires
* Start with lightweight desktop, i.e. openbox
  * Settle on standard openbox look and feel
  * Need to port obmenu graphical editor to NetBSD
  * slim is not pkgin install available and needs to be compiled.
* Provide some cool background wallpapers
* Auto populate rc.conf with proper desktop services.

## Things to consider