MemFCR contains the source files and build files for you to compile the code on your Mac or PC.

***
== Building for Linux / BSD / OS X ==

The following software is required:

* gcc (or equivalent)
* make
* golang
* socat if you want to test with Memsulate MEMS emulator

***

### Building for Mac OSX
I would recommend using homebrew to install the required tools and frameworks.

1. obtain the go library dependencies using
$ go get

2. to build dist/darwin/MemsFCR.app run
$ make

3. to build the executable only run
$ go build

### Building for Windows

A Windows build requires the following software:

* mingw_64
* make

Note that the MinGW Project also provides "MSYS", which is a more complete GNU
environment; installation of MSYS is _not_ necessary to build.

1. obtain the go library dependencies using
$ go get

2. to build dist/windows/memsfcr.exe run
$ make

3. to build the executable only run
$ go build

You will need also need the pre-packaged webview.dll and WebView2Loader.dll for the interface to run.
