```
Developing a Wiki page here describing how to build nedit-ng on Mac, Catalina 10.15.7
06 Nov 2020:  Started this Wiki page.
07 Nov 2020:  More work on it.
```

This documents a build of nedit-ng on MacOS Catalina 10.15.7 in November 2020. 

The Mac had Xcode 12.1 installed (latest for Catalina), also the Xcode Command-Line tools. To be sure those tools are installed, try `xcode-select --install` to install them. _(Actually, I don't know if Xcode or the Xcode Command-Line tools are needed, check this)._

Download the nedit-ng source, from the green button labelled "Code" at https://github.com/eteran/nedit-ng . This downloads file `nedit-ng-master.zip`.

We will assume from here on `nedit-ng-master` is in your home directory, denoted here as ~ or $HOME, but it can be anywhere.

Check if you have `cmake` installed, with `cmake --version`. The version should be 3.0 or later. If you need to install `cmake`, do this:

Install Cmake from https://cmake.org/  This installs a full Gui-based app. We only need the command-line tools here. Add these to your `$HOME/.bash_profile` with a line like:
`PATH=$PATH:/Applications/CMake.app/Contents/bin`

If you think you need to get the Cmake tools _ahead_ of the standard Mac commands, perhaps because there's an older cmake in the system, put the new bin ahead of the existing search path with:
`PATH=/Applications/CMake.app/Contents/bin:$PATH` You need to restart your Terminal shell for PATH changes to take effect - just open a new Terminal shell with Cmnd-T is the easiest.

The remaining packages can be easily installed with Homebrew. (See https://brew.sh/ for general background, and https://docs.brew.sh/Installation for installation info). _Actually homebrew can install cmake as well, but I didn't take that route._

Use the following to install Homebrew:

`mkdir homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C homebrew`

_(I already had brew installed from eons ago, so I just used `brew update` to update it)._


```
Still to do:
 - check if you already have bison, Qt, boost, and check the revs
 - if needed use brew to install bison, Qt, Boost.
 - use cmake and make to build nedit-ng
 - copy the binaries (nedit-ng, nc-ng, import-ng) to where you prefer them, make sure they're in your PATH
 - import your old nedit settings and macros with nedit-import
 - set preferred colour schemes in themes.xml
 - set preferred font and size


```


_Notes: the shell in use was bash, I have not transitioned to zsh yet. I only upgraded to Catalina last week._