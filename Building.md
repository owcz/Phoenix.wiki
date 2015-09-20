# Building Phoenix

Note: Make sure you have installed all [[dependencies|Dependencies]] before building Phoenix.

## Get the source
1. `git clone https://github.com/team-phoenix/Phoenix.git`
1. `cd Phoenix`
1. `git submodule init`
1. `git submodule update`
    - Windows: Use the MSYS shell

## Build Phoenix from Qt Creator
1. Start Qt Creator (Windows: `/mingw64/bin/qtcreator` from the MSYS shell), open the .pro file
1. You will be asked to create a build directory for Phoenix's build files and executable to reside. The default is fine!
1. Add an extra build step: Projects -> Build Steps -> Add Build Step -> Make -> Make arguments: install
1. Build -> Build All
1. Copy a set of [libretro cores](http://buildbot.libretro.com/stable/archive/stable/win-x86_64/) to the following location:
    - Windows (.dll files): `C:/Program Files/Libretro/Cores`
    - OS X (.dylib files): `/usr/local/lib/libretro`
    - Linux (.so files): `/usr/lib/libretro`
1. You can now run it.

## Build Phoenix from the terminal
_Windows: Use the MinGW shell (64-bit unless you have a good reason otherwise) for these steps._

_All platforms: You must have the Qt shared libraries on your path in order to actually run from the terminal. Qt Creator will set up these paths automatically so you don't have to. Why not try building from that instead?_

1. (from Phoenix) `cd ..`
1. `mkdir Phoenix-build`
1. `cd Phoenix-build`
1. `qmake ../Phoenix`
1. `make -j8`
1. `make install`
1. `cd debug`
1. Make sure you've followed step 5 from the above section (copying cores), and you can launch Phoenix! (`./phoenix`)

# Next step: [[Code Style|Code-Style]]