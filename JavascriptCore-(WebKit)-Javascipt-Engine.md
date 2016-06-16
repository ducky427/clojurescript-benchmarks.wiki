Make sure GCC v4.9+ is installed.

```bash
sudo apt install libicu-dev python ruby bison flex cmake build-essential ninja-build git gperf
git clone git://git.webkit.org/WebKit.git
cd WebKit
Tools/Scripts/build-webkit --jsc-only
```

More details [here](https://constellation.github.io/blog/2016/05/02/how-to-build-javascriptcore-on-your-machine/) and [here](https://github.com/mfikes/planck/wiki/JavaScriptCore-Build-Notes).