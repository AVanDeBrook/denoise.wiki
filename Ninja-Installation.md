Ninja is a build tool used compile project source files.

# Windows
Ninja's binary can be downloaded from their [release page on GitHub](https://github.com/ninja-build/ninja/releases). Extract the binary to a known directory and **add it to your system's `PATH` environment variable**. Make sure to restart any open shells/programs that will be using `ninja` so they get the updated `PATH` variable.

# Linux
Ninja is available as `ninja-build` through most package managers. This project was developed mainly on Ubuntu, Fedora, and RHEL based systems, so their installation instructions are below.
## Ubuntu
`ninja` can be installed through `apt`/`apt-get`:
```bash
sudo apt-get install ninja-build
```
## Fedora/RHEL
`ninja` can be installed through `dnf`/`rpm`/`yum`:
```bash
sudo dnf install ninja-build
```

