# OSX

You can install the dependencies of OTTO on your own or use a package manager like homebrew (https://brew.sh/) or macports (https://www.macports.org/)

## Compile using Homebrew

1. Open a terminal and run the following command to install homebrew:
 ```
 /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
 ```

2. If not already installed, install XCode's command tools (https://developer.xamarin.com/guides/testcloud/calabash/configuring/osx/install-xcode-command-line-tools)
 ```
 xcode-select --install
 ```

3. Install jack2 from http://jackaudio.org/downloads/ . (atm the homebrew version is too old, but this might change)

4. let's continue in a copy paste friendly way - adjust to your needs:
 ```
 # install a few tools (min. gcc version 7.2) 
 brew install gcc llvm cmake git
 # get OTTO repo from github (may take a while to install)
 git clone https://github.com/topisani/OTTO
 cd OTTO
 # adding homebrew and llvm/clang to your PATH:
 echo 'export PATH="/usr/local/opt/llvm/bin:$PATH"' >> ~/.bash_profile
 export CC=clang
 export CXX=clang++
 export CXXFLAGS=""
 export LDFLAGS="$(brew info llvm | grep LDFLAGS= | cut -d = -f 2 | tr '"' ' ')"
 # USE_LIBCXX is mandatory on OSX
 cmake . -DUSE_LIBCXX=ON -DDEBUG_UI=ON
 make 
 ```

5. in case you complied OTTO in another directory (f.ex. build), please copy the whole data directory over before starting OTTO

6. start jack in another terminal window:
 ```
 /usr/local/bin/jackd -X coremidi -d coreaudio -r 48000 -p 1024
 ```

7. start otto with:
 ```
 ./bin/otto
 ```

### For developers 
1. to run the test set:
 ```./bin/test```

2. to recompile OTTO:
 ```
 rm CMakeCache.txt
 rm -r CMakeFiles
 export CC=clang
 export CXX=clang++
 export CXXFLAGS=""
 export LDFLAGS="$(brew info llvm | grep LDFLAGS= | cut -d = -f 2 | tr '"' ' ')"
 cmake . -DUSE_LIBCXX=ON -DDEBUG_UI=ON
 make 
 ```
