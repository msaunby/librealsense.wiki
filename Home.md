# Building for R200 

As this is a "legacy" device, we need to go back to the tag v1.12.1

Unfortunately g++ has moved on, so the code won't compile without a few fixes.

Here's what I did.
```
git checkout tags/v1.12.1 -b R200
mkdir build
cd build
cmake ../ -DBUILD_EXAMPLES=true -DCMAKE_BUILD_TYPE=Release
make
```

Result is 

```
Scanning dependencies of target realsense
[  1%] Building CXX object CMakeFiles/realsense.dir/src/archive.cpp.o
In file included from /home/mike/intel/github/librealsense/src/archive.cpp:2:
In file included from /home/mike/intel/github/librealsense/src/archive.h:8:
/home/mike/intel/github/librealsense/src/types.h:577:14: error: no template named 'function' in namespace 'std'
        std::function<void()> continuation;
```

So added ```#include <functional>``` to ```archive.cpp``` and many other source files.
