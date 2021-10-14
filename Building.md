# Requirements

- [Visual Studio 2019, 2021](https://visualstudio.microsoft.com/downloads/)
- The following workloads: Desktop Development with C++, Node.js development
- The following individual components: C++ ATL for latest v142 build tools

# Preparation

- Download the [latest release](https://github.com/y9x/clientpp/releases/)'s source code or clone this repository for the latest commits and updates.
- Enter `libs/Release/`
- Extract `libcrypto-1_1-static.lib` from `libcrypto-1_1-static.zip` to the current folder

`libcrypto-1_1-static.lib` is over 100 MB, if it weren't compressed then the repo can't be pushed to GitHub

# Removing conflicting OpenSSL and zlib packages

These packages have higher priority than the ones included in this repository. To distribute a single exe, all libraries need to be built statically. Run the commands for your package manager in a terminal.

If you don't have any of the package managers listed below then you can ignore this.

vcpkg:

```sh
vcpkg remove openssl:x86-windows --recurse
vcpkg remove zlib:x86-windows --recurse
```

# Building the executable

1. Enter `Client/`
1. Open `Guru Client++.sln`
2. Select `Toolbar` -> `Build` -> `Build Solution`
3. Consider changing the build target (below the toolbar) from Debug to Release
4. Output will be found in the `Debug/` or `Release/` folder.

# Building the bootstrapper

1. Enter `Webpack/`
2. Install modules: `npm install`
3. Build: `npm run build-once`

# Building OpenSSL and zlib

Open both repository links and follow the instructions for building:

- https://github.com/kiyolee/openssl1_1-win-build#openssl1_1-win-build
- https://github.com/kiyolee/zlib-win-build

Build for Win32 Release and Win32 Debug

Replace existing files in the same structure as `include/openssl/` and `bin/`