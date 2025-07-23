# Installation and Usage

## Installation
In order to install, you can either download from the releases (TODO) or build it from source.  

## Building from source
In order to build from source, you need to have the OpenCV system library installed. See [here](https://github.com/twistedfall/opencv-rust/blob/master/INSTALL.md) to do so. Once you have the library installed, you can install the program with `cargo install svled` or by cloning the repository and running `cargo install --path .`, and then call the program with `svled`.  

## Downloading from releases
To use the releases, just head over to releases and download the most recent release. After you have it downloaded, open up a terminal or a command line prompt, change to the directory containing the unzipped release, and call it with `./svled`.  

## Usage
The following commands are provided:
```
Usage: svled [OPTIONS]

Optional arguments:
  -h, --help           print help message
  -v, --verbose        be verbose
  -c, --config CONFIG  specify a specific config file

Available commands:
  speedtest       perform a connection speedtest
  read-vled       play back a vled file
  calibrate       calibrate a svled container
  unity           send positions and connect to Unity
  send-pos        send positions to Unity
  connect-unity   connect to Unity
  driver-wizard   interactively create a ino/cpp file for your LED driver (Not working!)
  set-color       set a single leds color
  clear           clear the strip
  demo            run a simple demo
  convert-ledpos  convert an led position json into a C++ compatible constant
  list-cams       list functioning camera indexes
  post-process    re-run post processing on an position file
```

To get started, you should have already flashed the microcontroller, and connected it via WiFi or serial to your system. You will probably want to test the connection speed with `cargo run 