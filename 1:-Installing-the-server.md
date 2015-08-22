## Pre-Compiled Builds
Pre-compiled builds are faster to install and easier to use than compiling your own, and are recommended for beginners. However, if you have hardware for which no pre-compiled build exists it may be neccessary to compile yourself. Compiling yourself also has a significant performance advantage on modern machines. If you know how to use the command line or want extra speed you should compile Cuberite yourself. 

On Linux, simply paste this command into your terminal to install Cuberite:

`curl -s https://raw.githubusercontent.com/cuberite/cuberite/master/easyinstall.sh | sh`

For Windows or Mac builds, the main download location is the official homepage, with the latest builds available. For developers who want more control over the builds they download, they should visit the buildserver. 

Once you have downloaded the pre-conpiled builds, you can skip straight to Running Cuberite. 

***

## Compiling Cuberite Yourself
Compiling yourself takes longer and is more involved, but on modern processors can lead to a speed increase of up to 1.5 to 3x. If your operating system is not officially supported, compiling may be the only way to run Cuberite. 

The automatic compilation script is recommended. It takes care of the compilation process for you. You only need to copy this command to your Bash terminal: 

`bash -c "$(wget -O - https://raw.githubusercontent.com/cuberite/cuberite/master/compile.sh)"`

The rest of this section is for those who prefer to manually compile. 

**_Warning: This process requires use of the command line. If you are not familiar with it, it is recommended that you use the pre-compiled builds instead._**

### Linux/Mac/BSD
Compiling on Linux and related operating systems is easy and simple, although it does require some tools before you can get started. You need a C++ compiler (Clang++ or G++), a C compiler (Clang or GCC), Git, CMake and Make. A simple command to make sure these tools are installed (Ubuntu/Debian) is: 

`sudo apt-get install clang git cmake build-essential`

Once the tools are installed, you should clone the Git repo: 

```
git clone https://github.com/cuberite/cuberite.git
cd MCServer
git submodule update --init
```


You should then run the CMake process and compile: 

```
cmake . -DCMAKE_BUILD_TYPE=RELEASE
make . -j 2
```


**_This step may take longer on slow hardware like Raspberry Pis, up to several hours in some cases. However, subsequent compiles will be faster._** 

_**For a more detailed look at Build Flags and their utility (especially if you are compiling a build on a different machine than the one your are running it on), see below.**_ 

Once the compilation process is finished, the Cuberite executable will be placed inside the MCServer inside the repository that you downloaded. You can copy this folder anywhere you like, just make sure to copy the supporting files otherwise the server will not work properly. 

### Windows
Windows Stuff Here 

### Build Flags
Cuberite's build process supports a large number of flags for customising the builds. This section documents there meanings. Use these flags by adding -DFlag_name=Value to the cmake configuration command. For example to enable test generation using the `SELF_TEST` flag add: `-DSELF_TEST=ON`


**BUILD_TOOLS**

> Adds the Cuberite tools to the build. At the moment only MCADefrag and ProtoProxy are added. Define as ON to enable. Define as OFF to disable. 

**BUILD_UNSTABLE_TOOLS**

> Adds tools that are not working yet to the build. Currently is only Generator Performance Test. Used for developing these tools. Define as ON to enable. Define as OFF to disable. 

**SELF_TEST**

> Enables generation of tests and self-test startup code. Tests can be run with ctest and with makefiles make test. Define as ON to enable. Define as OFF to disable. 

**FORCE_32**

> Forces the build to use 32 bit builds on *nix systems. Define as ON to enable. Define as OFF to disable. 

**CROSSCOMPILE**

> Disables optimizations for the build host. This is important when building on a different machine from the one you will run Cuberite on as the build machine may support instructions the final machine does not. This flag only has any effect on linux. Define as ON to enable. Define as OFF to disable. 


## Running Cuberite
Once you have a compiled copy of Cuberite, with the supporting files (in most cases these are distributed with the executable, in a directory called MCServer), you can run the server and generate yourself a world. It's easy to run the server, although the method varies depending on the operating system you are using. 

### Windows
To run Cuberite on Windows, just double click on the executable. A command window will come up, and the world will generate. 

### Linux/Mac/BSD
To run Cuberite on Linux, Mac or FreeBSD, just run the executable in your shell: 
./MCServer

### Joining Cuberite
Just like Vanilla, once you've started Cuberite, you can join the server on localhost:25565, or just localhost in your minecraft client. 