If the build tools for this project have been installed through the distro's package manager, the build process should be fairly straightforward.

# Clone Project
Use the following to clone the project from the linux-build branch:
```bash
git clone -b linux-build https://github.com/AVanDeBrook/denoise.git && cd denoise
```

# Configure Project
`cmake` is used to configure the project.

Use the following to configure the project and generate the build files:
```bash
cmake -G Ninja -B build .
```
After running, a `build` directory should be created with the Ninja build files.

# Building Project
`ninja` is used to build the project.

Use the following to build the project:
```bash
ninja -C build
```
After a successful build, a binary should be created under `build/source/denoise`.

# Running
To run the project, execute the program normally (from terminal):
```bash
build/source/denoise
```