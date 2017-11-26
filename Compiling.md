OTTO is confirmed to run on the following OS and complier:
* Arch Linux - Clang and GCC
* Ubuntu 17.04 - Clang
* OSX 10.13.1 - Clang (macports)
* OSX 10.12.6 - Clang (homebrew)
* OSX 10.11.5 - Clang (homebrew)

# OSX

On OSX, you need at least clang 5.0, with its corresponding `libc++` implementation. You can install it from source, or using a package manager like [homebrew](https://brew.sh/) or [macports](https://www.macports.org/).


## Get dependencies using Homebrew

Open a terminal and run the following commands:

1. install homebrew:
 ```shell
 /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
 ```

2. If not already installed, install XCode's command tools
 ```shell
 xcode-select --install
 ```

3. Install jack2 from http://jackaudio.org/downloads/ . (at the moment the homebrew version is too old)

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

## Build and run the OTTO (for all OS')

1. Clone the OTTO repo to your local drive:
 ```shell
 git clone https://github.com/topisani/OTTO
 cd OTTO
 ```

2. Configure the build:
 the following command will print a lot of lines. If your setup is correct you should see a line with `The CXX compiler identification is Clang 5.0.0 `
 You can pass a couple of configure options to cmake, to see a list, run `cmake -LH`. For example, to disable the debug ui, configure otto with `cmake . -DOTTO_DEBUG_UI=OFF`
 ```shell
 cmake .
 ```

3. Build
 If cmake ran correctly, you should now be able to simply run 
 ```shell
 make
 ```

4. start jack in another terminal window:
 ```shell
 # for osx:
 jackd -X coremidi -d coreaudio -r 48000 -p 1024
 # for linux:
 jackd -X jackmidi -d coreaudio -r 48000 -p 1024
 ```

5. Start OTTO in the root of the git clone. In case you compiled OTTO in another directory (f.ex. build), make sure you still run it from the root of the clone, since it depends on the `data` folder at runtime.
 ```shell
 ./bin/otto
 ```

# Hints for developers

1. To run the test set:
 ```shell
 ./bin/tests
 ```

2. To recompile OTTO:
 Normally it's enough to run `make` again, but sometimes (for example when you add new files) you have to run `cmake .` 
 again. When you do so, make sure the correct environment variables are set. If something has really gone wrong with cmake, 
 you can clear its cache by running 
 ```shell
 rm -rf CMakeFiles CMakeCache.txt
 ```