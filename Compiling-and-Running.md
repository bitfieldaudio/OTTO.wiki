The OTTO is written in bleeding edge C++17 and is confirmed to run on the following OS and complier:
* Arch Linux - Clang and GCC
* Ubuntu 17.04 - Clang
* OSX 10.13.1 - Clang (macports)
* OSX 10.12.6 - Clang (homebrew)
* OSX 10.11.5 - Clang (homebrew)

Please read first the OS specific instructions ( [Linux](#linux), [OSX](#osx) ) and finally the [Build and run the OTTO](#build) below. We also have some [hints for developers](#developer) and a [Troubleshoot](#troubleshoot) section.

# <a name="linux"></a>Linux

. The biggest problem is the standard library. Currently only libstdc++ 7 has all that we need.


## Debian / Ubuntu

1. Install the dependencies.
   ```
   apt install jackd\
   libjack-jackd2-dev\
   libgles2-mesa-dev\
   libxrandr-dev\
   libxinerama-dev\
   libxcursor-dev\
   libgl1-mesa-dev\
   libxi-dev -y
   ```

2. The OTTO complies with gcc-7.2 or clang-5.0. If you don't have g++-7.2 or clang-5.0, google how to get it for your specific version.
   ```
   apt install gcc-7.2
   # apt install clang-5.0
   ```

3. You will also need cmake 3.8 or above, get it [from the official site](https://cmake.org/download/)

4. I recommend also installing patchage and jack-keyboard, but they are in no way required.
   ```
   apt install patchage\
      jack-keyboard
   ```

5. Move on to [build and run the OTTO](#build)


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
   export CXXFLAGS=""
   export LDFLAGS="$(brew info llvm | grep LDFLAGS= | cut -d = -f 2 | tr '"' ' ')"

   # To confirm that you've exported these variables correctly, call
   $CXX --version

   # You should see something like clang version 5.0.0
   ```
5. Move on to [build and run the OTTO](#build)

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
   ```
   server glx version string: 1.4
   client glx version string: 1.4
   GLX version: 1.4
   OpenGL version string: 2.1 Mesa 10.1.3
   OpenGL shading language version string: 1.20
   ```
   Here the supported OpenGL version is 2.1. The OTTO needs an OpenGL Version of 3.3 or more. Try to update your graphic card 
 driver.