# Installation

## Windows
You can simply download the .exe and start it like you would a normal program on Windows. You can find the downloadlinks here: [README](https://github.com/Cranc/Cafun-XML-Builder)

The Windows version needs the .Net Framework 4.5.2 from Windows. You can download it from the official [Microsoft](https://www.microsoft.com) site.

### Linux with Mono
For more information on Mono read the [Mono](https://github.com/Cranc/Cafun-XML-Builder/wiki/Mono) entry of this wiki.

Running the program on Linux you will need to first install Mono.

#### Install Mono on Linux (Ubuntu is used here)
you can find the Linux installation guide for other Linux systems [here](http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives).

I will explain it with Ubuntu:
open the terminal and enter:
> sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
> echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
> sudo apt-get update

this will add the Mono Project GPG signing key and the package repository to your system.

after you did this you will need to install the complete package

> sudo apt-get install mono-complete

after the installation you can download the cross-platform .exe [here](http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives) and start he program either by clicking the Cafun-XML-Gen.exe or with the terminal:
> mono Cafun-XML-Gen.exe (if you are in the directory where the .exe is located)
