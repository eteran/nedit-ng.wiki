
## Will I be able to import my settings from nedit?

At the current time, no. I wanted to break all X11 dependencies and that includes the Xresource system that Qt used for preference files. A tool to convert the settings may be created one day, but no effort has been made at this time.

## Why are some command line switches missing?

Several of the original command line switches no longer make sense in a portable Qt application. Some examples of these are:

* `-display`, not all platforms have a concept of a display, and for unix platforms, this is already handled with the `DISPLAY` environment variable. So not special handling is really needed.
* `-xrm`, nedit-ng does not use X resource files anymore, instead everything will be stored in the config file which by default will be found in `$HOME/.config/nedit-ng/config.ini`
* `-background` and `-foreground`, these options effected some of the color choices for Motif's widgets. Since we no longer use Motif, these are out of date. We will eventually have full theme support using Qt Style Sheets



