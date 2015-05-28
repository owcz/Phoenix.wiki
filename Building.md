# Building Phoenix

Note: Make sure you have installed all [[dependencies|Dependencies]] before building Phoenix.

## Get the source
1. `git clone https://github.com/team-phoenix/Phoenix.git`
    - Windows: Use the MSYS shell

## Build Phoenix from Qt Creator
1. Start Qt Creator (Windows: `/mingw64/bin/qtcreator` from the MSYS shell), open the .pro file
2. You will be asked to create a build directory for Phoenix's build files and executable to reside. The default is fine!
3. Build -> Build All
4. Copy `Phoenix/databases/systemdatabase.db` and a set of libretro cores (within a folder called `cores`) to the directory the executable resides:
    - Windows, Linux: top level of build directory
    - OS X: Inside of the .app folder: `build-directory/phoenix.app/Contents/MacOS`
5. You can now run it.

## Build Phoenix from the terminal
_Windows: Use the MinGW shell (64-bit unless you have a good reason otherwise) for these steps._

_All platforms: You must have the Qt shared libraries on your path in order to actually run from the terminal. Qt Creator will set up these paths automatically so you don't have to._

1. `mkdir Phoenix-build`
2. `cd Phoenix-build`
3. `qmake ../Phoenix`
4. `make -j8`
5. `cd debug`
6. Copy the system database, cores then launch Phoenix
    - Windows, Linux: 
        - `cp ../../Phoenix/databases/systemdatabase.db .`
        - `mkdir cores`
            - Copy a set of cores for your platform here
        - `./phoenix`
    - OS X: 
        - `cp ../../Phoenix/databases/systemdatabase.db ./phoenix.app/Contents/MacOS/`
        - `mkdir ./phoenix.app/Contents/MacOS/cores`
            - Copy a set of cores for your platform here
        - `./phoenix.app/Contents/MacOS/phoenix`

# Next step: [[Development Environment|Development-Environment]]