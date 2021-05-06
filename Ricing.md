# Ricing

Currently, several programs can be riced: `instantWM`, `instantMENU`, `dunst`, `rofi`

## InstantWM

### Resume

- InstantWM is themed by changing `~/.Xresources` and disabling `Autotheming` in `instantSETTINGS -> Appearance -> Autotheming`
- Every time there's a change in `~/.Xresources` you need to run ```xrdb ~/.Xresources'```
- Example values can be found at [instantNIX repo](https://github.com/instantOS/instantNIX/blob/master/utils/Xresources) and at [instantRICE unofficial theme store](https://uvera.github.io/instantrice/)
- The contents of the status in the top right can be replaced disabling `Status bar` in `instantSETTINGS -> instantOS -> Status bar`, and after that it's customized through `xsetroot -name "text here"` just like dwm.


### Values explained
- `instantwm.bgcolor` - top bar background color
- `instantwm.hoverbgcolor` - hovering over empty tag
- `instantwm.hovershadowcolor` - hovering over empty tag (shadow color)
- `instantwm.fontcolor` - text color of title bar, tag numbers, etc
- `instantwm.minimize` - unfocused sticky window indicator
- `instantwm.darkminimize` - unfocused sticky window indicator (dark shade)
- `instantwm.minimizedcolor` - minimized window title bar text color
- `instantwm.border` - unfocused window border color
- `instantwm.activeborder` - focused window border color
- `instantwm.activetag` - sticky window indicator
- `instantwm.darkactivetag` - sticky window indicator (dark shade)
- `instantwm.close` - close button color
- `instantwm.darkclose` - close button color (dark shade)
- `instantwm.hoverclose` - close button color on hover
- `instantwm.darkhoverclose` - close button color on hover (dark shade)
- `instantwm.focus` - active window on title bar
- `instantwm.darkfocus` - active window on title bar (dark shade)
- `instantwm.hoverfocus` - active window on title bar on hover
- `instantwm.darkhoverfocus` - active window on title bar on hover (dark shade)
- `instantwm.barheight` - title bar height
- `instantwm.font` - WM font

## InstantMENU

### Resume

- Same as instantWM

### Values explained

TBD

## dunst

### Resume

- Dunst is a highly configurable and lightweight notification daemon.
- Can be customized by modifying `~/.config/dunst/dunstrc`
- More info at [dunst project repo](https://github.com/dunst-project/dunst)
- Example config can be found [here](https://github.com/dunst-project/dunst/blob/master/dunstrc)

## rofi

### Resume

- Rofi is a window switcher, Application launcher and dmenu replacement
- Themes can be found at `/usr/share/rofi/themes/`
- To run custom themes, you can change the default appmenu script (`~/.config/instantos/default/appmenu`) to the following
`rofi -show drun -modi drun -theme PATH_TO_RASI_FILE -me-select-entry '' -me-accept-entry 'MousePrimary'`, replacing `PATH_TO_RASI_FILE` with absolute path to rasi file


