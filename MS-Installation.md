### Build the Server

Building the server requires the Files stored on Github.
Move to Home folder of user _**Ubuntu**_

`cd /home/ubuntu`

#### Download the Server Files.

`git clone --recursive https://github.com/FrancoisDigitel/Private-Darkflame-Server`

### Create the build directory, preserving it if it already exists

`mkdir -p build`

`cd build`

### Run CMake to generate make files

`cmake ..`

### Run make to build the project. 

_To build utilizing multiple cores, append `-j` and the amount of cores to utilize, for example `make -j8`_

`make`