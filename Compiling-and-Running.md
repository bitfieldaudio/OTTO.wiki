The OTTO is written in bleeding edge C++17 and is confirmed to run on the following OS and compilers:
* Arch Linux - Clang and GCC
* Ubuntu 17.04 - Clang and GCC
* Ubuntu 14.04 - Clang and GCC
* OSX 10.13.1 - Clang (macports)
* OSX 10.12.6 - Clang (homebrew)
* OSX 10.11.5 - Clang (homebrew)
* OSX 10.13.2 - Clang (homebrew)

Additionally, it is [tested continuously](https://travis-ci.org/topisani/OTTO) on
* Ubuntu 14.04 - Clang and GCC
* OSX Xcode 9.1 - Clang (homebrew)

Since the OTTO is written in C++17, you need a new compliant C++ compiler. This basically means `clang >= 5.0` or `GCC >= 7.2`. For the same reason, you will need `cmake >= 3.8`.

The OTTO builds most of its dependencies itself, so all you really need to install is [jack](http://jackaudio.org), and on some platforms the dependencies of [glfw](https://github.com/glfw/glfw), which is used for window creations and user input integration.

Please read first the OS specific instructions ( [Linux](#linux), [OSX](#osx) ) on how to install the dependencies, and finally the [Build and run the OTTO](#build) below. We also have some [hints for developers](#developer) and a [Troubleshoot](#troubleshoot) section.


# <a name="linux"></a>Linux

You should be able to adapt the debian/ubuntu specific instructions below to your distro. If you do so, feel free to write up a guide and put it here.

## On Raspbian Lite

The OTTO-prototype-1 runs on a Raspberry Pi-3. The following instructions run you through the process of getting OTTO to run on it.

### Prerequisites

-   Flash Raspbian Lite on an SD card (e.g. with Etcher)
    
-   Log in with default login: pi, password: raspberry
    
-   Change the password with `sudo raspberry-config`
    
-   Update the kernel with:
    
    ```bash
    $ sudo rpi-update
    $ sync
    $ sudo reboot
    ```
    
-   Update the packages with
    
    ```bash
    $ sudo apt-get update && sudo apt-get upgrade
    ```
    
-   Make sure your DAC is connected, and working. You can test it with
    
    ```bash
    $ speaker-test -c 2
    ```
    
    Ideally, you should see *something similar to the example* when you run the two following commands:
    ```bash
    $ aplay -l
    **** List of PLAYBACK Hardware Devices ****
     card 0: Audio[Fe-Pi Audio], device 0: Fe-Pi HiFi sgtl5000-0 []
    Subdevices: 1/1
    Subdevice #0: subdevice #0
    ```    
    ```bash
    $ arecord -l
    **** List of CAPTURE Hardware Devices ****
    card 0: Audio[Fe-Pi Audio], device 0: Fe-Pi HiFi sgtl5000-0 []
    Subdevices: 1/1
     Subdevice #0: subdevice #0
    ```


### 1. Installing clang6 from precompiled binaries

```bash
$ mkdir dl && cd dl
$ wget http://releases.llvm.org/6.0.0/clang+llvm-6.0.0-armv7a-linux-gnueabihf.tar.xz
$ tar xvf clang*
$ cd clang*
$ sudo cp -Rv * /usr/local/
$ echo 'export CXX=clang++ CC=clang' >> ~/.bashrc
```

### 2. Installing cmake 3.12.0 from the sources

```bash
$ cd ~/dl
$ wget https://cmake.org/files/v3.12/cmake-3.12.0-rc1.tar.gz
$ tar xvf cmake*
$ cd cmake*
$ ./bootstrap
$ sudo make
$ sudo make install
```

PLEASE NOTE: `./boostrap` and building on the Raspberry Pi takes a looooong time, so if you're feeling lucky, you can run the following, and go for a walk:

```bash
$ ./bootstrap && sudo make && sudo make install
```

### 3. Installing Jack from the sources

The default jack binary, available in the apt repos, requires dbus, which only runs in an x server. In order to use jack, we need to recompile it from the sources.

```bash
$ sudo apt-get install libasound2-dev libjack-jackd2-dev
$ git clone git://github.com/jackaudio/jack2.git 
$ cd jack2
$ ./waf configure --alsa --prefix=/usr --libdir=/usr/lib/arm-linux-gnueabihf
$ ./waf
$ sudo ./waf install
$ sudo rm /usr/bin/jackdbus
```

## 4. Updating man to include jack's and clang's man pages

```bash
$ sudo mandb
```

// TODO: find how to install cmake's man pages as well

### 5. Cloning the OTTO repo and building

Note: you may have to [create ssh keys](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) and [add them to your github account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

```bash
$ git clone git@github.com:topisani/OTTO.git
$ cd OTTO
$ git checkout develop-topisani
$ rm external/src/gl3w.c
$ cmake -DOTTO_BOARD=rpi-proto-1 -DOTTO_USE_LIBCXX=ON .
$ make
```

### 6. Launching OTTO

```bash
$ boards/rpi-proto-1/doc/jackstart.sh
$ bin/otto
```

## Debian / Ubuntu

1. Install the runtime dependencies.
   ```shell
   apt install jackd\
   libjack-jackd2-dev\
   libxrandr-dev\
   libxinerama-dev\
   libxcursor-dev\
   libgl1-mesa-dev\
   libxi-dev -y
   ```

2. The OTTO complies with gcc-7.2 or clang-5.0. If you don't have g++-7.2 or clang-5.0, google how to get it for your specific version.
   ```shell
     apt install gcc-7.2
   # apt install clang-5.0
   ```
   Remember to set these environment variables to the correct paths, so cmake picks up the right compiler.
   ```shell
     export CC=gcc-7.2 CXX=g++-7.2
   # export CC=clang-5.0 CXX=clang++-5.0
   ```
   Those of course have to be set in every new shell you open, so consider adding them to your `~/.profile`

3. You will also need cmake 3.8 or above, get it [from the official site](https://cmake.org/download/) for now

4. Move on to [build and run the OTTO](#build)


# <a name="osx"></a>OSX

On OSX, you need at least clang 5.0, with its corresponding `libc++` implementation. You can install it from source, or using a package manager like [homebrew](https://brew.sh/) or [macports](https://www.macports.org/).


## Get dependencies using Homebrew

Open a terminal and run the following commands:

1. install homebrew:
   ```shell
   /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```

2. If not already installed, install XCode's command tools:
   ```shell
   xcode-select --install
   ```

3. Install jack2 from http://jackaudio.org/downloads/ . (at the moment the homebrew version is too old). To enable audio and midi support, change the content of the file `~/.jackdrc` to:
   ```shell
   # file ~/.jackdrc
   /usr/local/bin/jackd -Xcoremidi -dcoreaudio -r48000 -p1024
   ```

4. install the dependencies and prepare your environment:
   ```shell
   # Install dependencies (cmake 3.8+ and clang 5.0 and git)
   brew install llvm cmake git

   # add llvm/clang to your PATH:
   echo 'export PATH="/usr/local/opt/llvm/bin:$PATH"' >> ~/.bash_profile

   # Use these exports on every new shell you want to compile OTTO (or add them to your ~/.bash_profile)
   export CC=clang
   export CXX=clang++
   export CXXFLAGS="-I/usr/local/opt/llvm/include -I/usr/local/include"
   export LDFLAGS="-L/usr/local/lib $(brew info llvm | grep LDFLAGS= | cut -d = -f 2 | tr '"' ' ')"

   # To confirm that you've exported these variables correctly, call
   $CXX --version

   # You should see something like clang version 5.0.0
   ```
5. Move on to [build and run the OTTO](#build)

# <a name="windows"></a> Windows

Currently, noone has successfully built the OTTO on windows, but the work required to do so _should_ be minimal. Once again, feel free to take a stab at this

# <a name="build"></a> Build and run the OTTO (for all OS')

1. Clone the OTTO repo to your local drive:
   ```shell
   git clone https://github.com/topisani/OTTO
   cd OTTO
   ```

2. Configure the build:
   the following command will print a lot of lines. If your setup is correct you should see a line with `The CXX compiler identification is Clang 5.0.0 `.
   You can pass a couple of configure options to cmake, to see a list, run `cmake -LH`. For example, to disable the debug ui, configure otto with `cmake . -DOTTO_DEBUG_UI=OFF`
   ```shell
   cmake .
   ```

3. Build
   If cmake ran correctly, you should now be able to simply run 
   ```shell
   make
   ```

4. Start OTTO in the root of the git clone. In case you compiled OTTO in another directory (f.ex. build), make sure you still run it from the root of the clone, since it depends on the `data` folder at runtime.
   ```shell
   ./bin/otto
   ```

# <a name="developer"></a> Hints for developers

1. To run the test set:
   ```shell
   ./bin/tests
   ```

2. To recompile OTTO:
   Normally it's enough to run `make` again, but sometimes (for example when you add new files) you have to run `cmake .` again. When you do so, make sure the correct environment variables are set. If something has really gone wrong with cmake, you can clear its cache by running 
   ```shell
   rm -rf CMakeFiles CMakeCache.txt
   ```

3. normally jackd messages are filling up the terminal window. if you want to prevent it, run jackd in another terminal window. You can run with the arguments defined in ~/.jackdrc :
   ```shell
   source ~/.jackdrc
   ```


# <a href name="troubleshoot"></a> Troubleshoot

## Linux

1. Error `GLX: Failed to create context: GLXBadFBConfig`:
   Check the OpenGL Version your driver supports with `glxinfo | grep version`. You will see an output similar to:
   ```shell
   server glx version string: 1.4
   client glx version string: 1.4
   GLX version: 1.4
   OpenGL version string: 2.1 Mesa 10.1.3
   OpenGL shading language version string: 1.20
   ```
   Here the supported OpenGL version is 2.1. The current OTTO graphics implementation needs an OpenGL Version of 3.3 or more. Try to update your graphic card driver. If thats not possible, take a look at adapting/rewriting [glfw-impl.cpp](https://github.com/topisani/OTTO/blob/master/src/core/ui/glfw-impl.cpp)for your driver, and submit a pull request!