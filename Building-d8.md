## Building d8 for linux

- git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
- export PATH=`pwd`/depot_tools:"$PATH"
- fetch v8 && cd v8
- export GYP_GENERATORS=ninja
- gypfiles/gyp_v8
- ninja -C out/Release d8

See [this](https://github.com/v8/v8/wiki/Building%20with%20Gyp) and [this](https://github.com/shufo/docker-v8/blob/master/Dockerfile) for details.