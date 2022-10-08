# Requirements

- [Visual Studio](https://visualstudio.microsoft.com/downloads/)
  - The following workloads: Desktop Development with C++
  - The following individual components: C++ ATL for relevant build tools
- [NodeJS LTS](https://nodejs.org/en/download/)
- [CMake CLI](https://cmake.org/download/)
- [Git CLI](https://git-scm.com/downloads)
- [Nuget](https://learn.microsoft.com/en-us/nuget/consume-packages/install-use-packages-nuget-cli#prerequisites)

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
$ nuget install -OutputDirectory packages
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
