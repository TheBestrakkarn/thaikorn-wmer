## Thaikorn

> "I like what i like" - Hathaikorn, 2026  
> "README is like swindle wm bcs it based on swindle"

Thaikorn is a fork of [dwl](https://codeberg.org/dwl/dwl) and [swindle](https://github.com/darealtanya/swindle) that was designed from the start with one goal: to make it feel like the poor man's Hyprland. It has the following:

* NO vfx
* Uses Swindle WM documentation
* Only 1 tiling layout (dwindle)

> Actually took some parts of [MangoWM](https://github.com/mangowm/mango) (the `ext-workspaces` implementation).

## Dependencies

* `libinput`
* `wayland`
* `wlroots-0.20` (compiled with the libinput backend)
* `xkbcommon`
* `lua` (5.4)
* `wayland-protocols` (compile-time only)
* `pkg-config` (compile-time only)

On **Chimera Linux**, install the build dependencies with:
```sh
doas apk add clang lld pkgconf wayland-devel wayland-protocols wlroots0.20-devel libxkbcommon-devel libinput-devel lua5.4-devel pixman-devel seatd-devel
```

Then run `make` followed by `doas make install` (installs to `/usr/local/bin/` by default).

## Things that are good to have

* [foot](https://github.com/alacritty/alacritty](https://gitlab.com/dnkl/foot)

## Known Issues

N/A

## Configuration

Read `example/config.lua`. It gives you a basic idea of how configuring Thaikorn/Swindle works.

> **Note:** Copy `/etc/thaikorn/config.lua` (or `example/config.lua`) into `~/.config/thaikorn/config.lua` before starting Thaikorn, because it won't start without it.

## Checklist

> No checklist bcs i like minimal 555, I'm actually Thai people btw.

- [ ] infinity desktop in future?

## nvm just boring and writing

> idk why i use google pixel 10 pro but i like it. I like Gentoo linux but Solus linux is good too and i main Solus now bcs Gentoo is uyiqtfr6134tr836gtf673qg^$%@!E#Etrfyrtw 

## License

GPL-v3 (inherited from `dwl` and `swindle`—see `LICENSE`).
