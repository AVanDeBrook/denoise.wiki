The following dependencies are used for building and running this project:
* [NVIDIA Audio Effects SDK](https://developer.nvidia.com/maxine-getting-started#audio-effects-sdk)
  * [CUDA Toolkit 11.3](https://developer.nvidia.com/cuda-11-3-1-download-archive?target_os=Linux)
* [libsndfile](https://libsndfile.github.io/libsndfile/)

# Installation and Set Up
## NVAFX SDK
Download the Audio Effects SDK tarball from [here](https://developer.nvidia.com/maxine-getting-started#audio-effects-sdk) and unpack it to `/usr/local` like below:
```bash
sudo tar xvf NVIDIA_AFX_SDK_Linux_1.1.0.34.tar.gz -C /usr/local
```

## CUDA Toolkit 11.3
Refer to CUDA download page for most up-to-date instructions.
### Fedora/RHEL
Run the following to download and install CUDA Toolkit 11.3:
```bash
source /etc/os-release
# Only Fedora 33 is supported, RHEL 7 and 8 also supported
wget https://developer.download.nvidia.com/compute/cuda/11.3.1/local_installers/cuda-repo-$ID$VERSION_ID-11-3-local-11.3.1_465.19.01-1.x86_64.rpm
sudo dnf install ./cuda-repo-$ID$VERSION_ID-local-11.3.1_465.19.01-1.x86_64.rpm
sudo dnf clean all
sudo dnf module install nvidia-driver:latest-dkms
sudo dnf install cuda
```
**After CUDA Toolkit is installed reboot the system, so the drivers can install/link correctly.**

# libsndfile 
The development package for `libsndfile` is needed to build this project on Linux distros.
## Fedora/RHEL
```bash
sudo dnf install libsndfile-devel
```
## Ubuntu
```bash
sudo apt-get install libsndfile1-dev
```