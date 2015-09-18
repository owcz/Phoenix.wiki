# Building Phoenix

Note: Make sure you have installed all [[dependencies|Dependencies]] before building Phoenix.

## Get the source
1. `git clone https://github.com/team-phoenix/Phoenix.git`
2. `cd Phoenix`
3. `git submodule init`
4. `git submodule update`
    - Windows: Use the MSYS shell

## Build Phoenix from Qt Creator
1. Start Qt Creator (Windows: `/mingw64/bin/qtcreator` from the MSYS shell), open the .pro file
2. You will be asked to create a build directory for Phoenix's build files and executable to reside. The default is fine!
3. Add an extra build step: Projects -> Build Steps -> Add Build Step -> Make -> Make arguments: install
4. Build -> Build All
5. Copy a set of libretro cores to the following location:
    - Windows: `C:/Program Files/Libretro/Cores`
    - OS X: `/usr/local/lib/libretro`
    - Linux: `/usr/lib/libretro`
6. You can now run it.

## Build Phoenix from the terminal
_Windows: Use the MinGW shell (64-bit unless you have a good reason otherwise) for these steps._

_All platforms: You must have the Qt shared libraries on your path in order to actually run from the terminal. Qt Creator will set up these paths automatically so you don't have to. Why not try building from that instead?_

1. `mkdir Phoenix-build`
2. `cd Phoenix-build`
3. `qmake ../Phoenix`
4. `make -j8`
5. `make install`
6. `cd debug`
7. Make sure you've followed step 5 from the above section (copying cores), and you can launch Phoenix! (`./phoenix`)

# Next step: [[Code Style|Code-Style]]