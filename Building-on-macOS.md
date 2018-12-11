Use [Homebrew](https://brew.sh) to install dependencies:

```
brew install boost graphviz qt yaml-cpp
```

Check out the project sources:

```
git clone https://github.com/schulmar/Templar.git
cd Templar
git checkout feature/templight2
git submodule update --init --recursive
```

Make a build directory and compile inside it

```
mkdir build && cd build
cmake "-DCMAKE_CXX_FLAGS=-isystem $(brew --prefix graphviz)/include" ..
make
```

Almost!

This header is missing: `boost/iterator/iterator_facade.hpp`