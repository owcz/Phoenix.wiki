# Building Phoenix

## Build Phoenix from Qt Creator
1. Start Qt Creator (`/mingw64/bin/qtcreator` from the MSYS shell), open the .pro file
2. You will be asked to create a build directory for Phoenix's build files and executable to reside. The default is fine!
3. Build -> Build All
4. Copy `Phoenix/databases/systemdatabase.db` and a set of libretro cores (within a folder called `cores`) to the directory the executable resides:
    - Windows, Linux: top level of build directory
    - OS X: Inside of the .app folder: `build-directory/phoenix.app/Contents/MacOS`
5. You can now run it.

## Build Phoenix from the terminal
1. `git clone https://github.com/team-phoenix/Phoenix.git`
    - Windows: Use the MSYS shell for this line only, use MinGW shell for the remaining steps
2. `mkdir Phoenix-build`
3. `cd Phoenix-build`
4. `qmake ../Phoenix`
5. `make -j8`
6. `cd debug`
7. Copy the system database, cores then launch Phoenix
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
