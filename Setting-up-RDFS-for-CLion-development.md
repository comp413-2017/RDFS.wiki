These are the steps I took to get RDFS project setup with CLion on OSX:

TODO(ejd6): add instructions for installing/linking hadoop hdfs 

* Make sure you have [homebrew](https://brew.sh/) and [MacPorts](https://www.macports.org/) installed
  * This is just what I used, there are probably other ways to download these programs.
* Open RDFS/CMakeLists.txt with CLion (File > Import Project > choose file)
  * You will probably get build errors
  * Note: I had to make sure CLion is using the cmake installed on my computer (NOT bundled cmake)
    * Check Preferences > Build, Execution, Deployment > Toolchains
  * You can install cmake from [here](https://cmake.org/install/)
  * Update it to at least v3.8 using `brew upgrade cmake`
* Install protoc on your computer if necessary
  * `brew install protobuf`
* Install/upgrade protobuf to make Clion link correctly
  * Follow instructions in this link for Mac: 
    https://apache.googlesource.com/camel/+/refs/heads/master/components/camel-protobuf/ReadMe.md?autodive=0%2F
  * Check that proto headers are at /usr/local/include/google/protobuf/
  * In Clion, do File -> Synchronize and File -> Reload CMake Project
* Install zookeeper to make Clion link
  * Follow instructions in this link for Mac:
    http://macappstore.org/zookeeper/
  * Check that the Zookeeper header file is at /usr/local/include/zookeeper/zookeeper.h
  * In Clion, do File -> Synchronize and File -> Reload CMake Project
* Make Clion find hadoop::hdfs
  * Navigate to a proto file in RDFS/proto (e.g. acl.proto)
  * If at the top of the file, there is a yellow line suggesting to install a CLion plugin to compile *.proto, 
    install the plugin. CLion should be able to compile the protos and generate hadoop::hdfs namespace correctly.
* Install boost on if necessary
  * `sudo port install boost`
* Download Google Test if necessary (run the following commands from where you want to install google test)
  * `wget https://github.com/google/googletest/archive/release-1.8.0.zip`
  * `unzip release-1.8.0.zip`
  * `rm release-1.8.0`
  * `cd googletest-release-1.8.0/googletest`
  * `cmake .`
  * `make`
  * In CLion:
    * Preferences > Build, Execution, Deployment > CMake
    * Add to environment variables:
      * Name: GTEST_ROOT
      * Value: \<path-to-googletest\> 

* Follow similar instructions (make and set environment variable) for Google Mock.
* See the [lint page](https://github.com/comp413-2017/RDFS/wiki/Lint) CLion cpplint plugin installation instructions.