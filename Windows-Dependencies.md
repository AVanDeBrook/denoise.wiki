# Dependencies
The Windows build of this program depends on the following libraries:
* [NVIDIA Audio Effects SDK](https://www.nvidia.com/en-us/geforce/broadcasting/broadcast-sdk/resources/) - Used for applying audio effects
* [Windows Version of the sndfile Library](https://github.com/libsndfile/libsndfile/releases/) - Used for reading and writing sound files

# Installation and Set Up
## NVAFX SDK
The NVIDIA Audio Effects SDK installer will download and install all the files needed and set and environment variable (called `NVAFX_SDK_DIR`) to keep track of the location. **You should put the path referenced by this variable on the system path as well** so the program can link to the NVAFX DLLs at runtime.

## sndfile
An installer for libsndfile is available [here](http://www.mega-nerd.com/libsndfile/#Download) although I would recommend downloading the most recent release from [libsndfile's releases page in GitHub](https://github.com/libsndfile/libsndfile/releases/).

If you used the installer to download and set up libsndfile, the binaries should be in the `C:\Program Files\Mega-Nerd\libsndfile\bin` directory, otherwise you will need to keep track of the files yourself. Regardless, **the libsndfile `bin` path should be added to the system path** (again so the DLLs can be linked at runtime).