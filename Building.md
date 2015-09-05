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
5. Copy a set of libretro cores (within a folder called `cores`) to the directory the executable resides:
    - Windows, Linux: top level of build directory
    - OS X: Inside of the .app folder: `build-directory/phoenix.app/Contents/MacOS`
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
7. Copy some cores, then launch Phoenix
    - Windows, Linux: 
        - `mkdir cores`
            - Copy a set of cores for your platform here
        - `./phoenix`
    - OS X: 
        - `mkdir ./phoenix.app/Contents/MacOS/cores`
            - Copy a set of cores for your platform here
        - `./phoenix.app/Contents/MacOS/phoenix`

# Next step: [[Code Style|Code-Style]]