These are the steps I took to get RDFS project setup with CLion on OSX:

TODO: get .proto files compiled and linked correctly

* Make sure you have [homebrew](https://brew.sh/) and [MacPorts](https://www.macports.org/) installed
  * This is just what I used, there are probably other ways to download these programs.
* Open RDFS/CMakeLists.txt with CLion (File > Import Project > choose file)
  * You will probably get build errors
  * Important: make sure CLion is using the cmake installed on your computer (NOT bundled cmake)
    * Check Preferences > Build, Execution, Deployment > Toolchains
  * You can install cmake from [here](https://cmake.org/install/)
  * Update it to at least v3.8 using `brew upgrade cmake`
* Install protoc on your computer if necessary
  * `brew install protobuf`
* Install boost on if necessary
  * `sudo port install boost`
* Download Google Test if necessary (run the following commands from where you want to install google test)
  * `wget https://github.com/google/googletest/archive/release-1.8.0.zip`
  * `unzip release-1.8.0.zip`
  * `rm release-1.8.0.zip`
  * `nano ~/.bash_profile` (or `~./bashrc`, or `~/.zshrc`)
  * Add this line to the bottom of your terminal profile
    * `export GTEST_ROOT="<path-to-googletest/include>"`
    * replace `<path-to- ... >` with the absolute pathname of the `include` directory in `googletest`.
    * Note: you may have to quit/restart your terminal and/or CLion for this change to take effect.

 