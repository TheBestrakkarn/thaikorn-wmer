## Thaikorn

> "I like what i like" -Hathaikorn, 2026
> "README is like swindle wm bcs it based on swindle"


Thaikorn is a fork of [dwl](https://codeberg.org/dwl/dwl) and [swindle](https://github.com/darealtanya/swindle) that was designed from the start with one goal: to make it feel like the poor man's Hyprland. It has the following:

* NO vfx
* Use Swindle wm documentation
* only 1 tiling layout (dwindle)
 
> Actually took some parts of [MangoWM](https://github.com/mangowm/mango) (the ext-workspaces implementation).

## Dependencies

* libinput
* wayland
* wlroots-0.20 (compiled with the libinput backend)
* xkbcommon
* wayland-protocols (compile-time only)
* pkg-config (compile-time only)

Install these (and their `-devel` versions if your distro has separate
development packages) and run `make` followed by `doas/sudo make install`, if you wish to install it (installs to /usr/local/bin/ by default). 

## Things that are good to have

* [alacritty](https://github.com/alacritty/alacritty/tree/master)


## Known Issues

N/A

## Configuration

read example/config.lua. It should give you a basic idea of how configuring swindle works. 

> note: it's best to copy /etc/swindle/config.lua into XDG_HOME_DIR/.config/swindle/ before you attempt to 
start swindle because it (swindle) won't start without it

## Checklist

> No checklist bcs i like minimal 555, I'm actually Thai people btw.

## License

GPL-v3, probably
