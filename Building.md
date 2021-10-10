## Requirements

- [Visual Studio](https://visualstudio.microsoft.com/downloads/)
- Desktop Development with C++
- C++ ATL for latest v142 build tools
- NodeJS

## Preparing the repository

- Clone the repo
- Enter `libs/Release/`
- Extract `libcrypto-1_1-static.lib` from `libcrypto-1_1-static.zip` to the current folder

`libcrypto-1_1-static.lib` is over 100 MB, if it weren't compressed then the repo can't be pushed

## Removing conflicting OpenSSL and zlib packages

These packages have higher priority than the ones included in this repository. To distribute a single exe, all libraries need to be built statically.

vcpkg:

```sh
vcpkg remove openssl:x86-windows --recurse
vcpkg remove zlib:x86-windows --recurse
```

## Building the executable

1. Enter `Client`
1. Open `Guru Client++.sln`
2. Select `Toolbar` -> `Build` -> `Build Solution`
3. Output will be found in the `Debug` or `Release` folder.

## Building the bootstrapper

1. Enter `Webpack`
2. Install modules: `npm install`
3. Build: `npm run build-once`