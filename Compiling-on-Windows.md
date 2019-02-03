**nedit-ng** is generally coded to maximally source portable. Since the tools can be acquired for free, this walkthrough will involve the following dependencies:

Dependency                                                     | Version Recommended
-------------------------------------------------------------- | ----------------
[Visual Studio](https://visualstudio.microsoft.com/downloads/) | >= 2017 Community Edition
[Qt Creator](https://www.qt.io/download)                       | >= 5.9
[Boost](http://boost.org) (Headers Only)                       | >= 1.35
[CMake](https://cmake.org)                                     | >= 3.0

The boost requirement is header only, so you should only need to place the headers in a known location. I installed them into `C:\Libraries\boost_1_68_0\`

When installing Qt, make sure that the proper version of Qt's library are installed. For me, they are "msvc2017_64" and were installed in `C:\Qt`.

---

Once the build dependencies are all installed, and you have either downloaded the source for nedit-ng or clone the repo from git, you can open Qt creator.

* Select the **File** Menu
* Choose **Open File or Project**
* Browse to the directory containing the **nedit-ng** source code, and select `CMakeLists.txt`
* You will see a "Configure Project" screen, which should offer some options similar to "Desktop Qt 5.9.7 MSVC2017 64-bit", the defaults are typically fine, so you can select "Configure Project" on the lower right.
* If you don't see options with "MSVC2017" in them, then Qt Creator did not find Visual Studio's compiler toolchain properly.
