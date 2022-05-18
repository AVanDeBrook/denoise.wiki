Assuming the build tools and dependencies have been set up correctly, the process of building and running the program is very simple.

# Clone Project
Clone the project from the master branch using the following:
```
git clone https://github.com/AVanDeBrook/denoise.git && cd denoise
```

# Configure Project
`cmake` is used to configure the project (i.e. find a compiler, generate build files, etc.).

Use the following to set up the Windows build of the project:
```
cmake -G Ninja -B build .
```
After running this command, a `build` directory will be created with the `ninja` build files.

# Build Project
`ninja` is a common build tool and is used to build this project.

Use the following to build the project (from scratch and for subsequent builds):
```
ninja -C build
```
Ninja is usually invoked in the directory in which the build files are present (e.g. `build.ninja`). The command above will cause `ninja` to change directories to the `build` directory and then invoke the main program.

After a successful build, the executable will be in the `build\source\denoise` directory (unless modified).

# Running
To run the project, simply execute the binary (preferably from command line):
```
build\source\denoise
```