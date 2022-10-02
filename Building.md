# Requirements

- [Visual Studio 2019, 2021](https://visualstudio.microsoft.com/downloads/)
- The following workloads: Desktop Development with C++, Node.js development
- The following individual components: C++ ATL for latest v142 build tools

# Quick build

Clone the repository:

```sh
$ git clone --recurse-submodules https://github.com/6ct/clientpp.git
> Cloning into clientpp...
$ cd clientpp
```

## Frontend

Install the frontend:

```sh
$ cd frontend
$ npm install
```

Build the frontend:

```sh
$ npm run build
$ cd ..
```

## Client

Install NUGET packages:

```sh
$ nuget install packages.config
```

Configure CMake:

```sh
$ mkdir build
$ cd build
$ cmake ../ -A WIN32 # By default, we target x86 for the best compatibility.
```

Build:

```sh
$ cmake --build .
```
