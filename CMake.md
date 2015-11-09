## CMake usage

* create a (out of source) build directory, e.g. Build/Release
* cd to build directory
* call cmake from build directory for CMakeLists.txt in a directory, e.g. ../../Synths:
     cmake -C../../Synths/CMake.Release.config ../../Synths
* now all make files are generated
* now, call make for the actual build: 
     make


