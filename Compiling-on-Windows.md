**nedit-ng** is generally coded to maximally source portable. Since the tools can be acquired for free, this walkthrough will involve the following dependencies:

Dependency                                                     | Version Recommended
-------------------------------------------------------------- | ----------------
[Visual Studio](https://visualstudio.microsoft.com/downloads/) | >= 2017 Community Edition
[Qt Creator](https://www.qt.io/download)                       | >= 5.9
[Boost](http://boost.org) (Headers Only)                       | >= 1.35
[CMake](https://cmake.org)                                     | >= 3.0

The boost requirement is header only, so you should only need to place the headers in a known location. I installed them into `C:\Libraries\boost_1_68_0\`

When installing Qt, make sure that the proper version of Qt's library are installed. For me, they are "msvc2017_64" and were installed in `C:\Qt`.