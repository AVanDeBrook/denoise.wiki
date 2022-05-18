CMake is used to automatically detect the build tools present on the system and create build files based on them.

# Windows
On Windows, CMake can be downloaded and installed from [here](https://cmake.org/download/). The installer will take care of all the installation and set up details, including adding `cmake` to the system path.

# Linux
CMake is available on most Linux distro package managers. This project was developed mainly on Ubuntu, Fedora, and RHEL based distros, so those installation instructions will be below.
## Ubuntu
CMake can be installed through `apt`/`apt-get`:
```bash
sudo apt-get install cmake
```
## Fedora/RHEL
CMake is available through the default RPM repos on Fedora and RHEL and can be installed through `dnf`/`rpm`/`yum`.
```bash
sudo dnf install cmake
```