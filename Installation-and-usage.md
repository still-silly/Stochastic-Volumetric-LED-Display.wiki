# Installation and Usage

## Installation
In order to install, you can either download from the releases (TODO), [actions](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions) or build it from source.  

Please note that the only release that is statically linked to OpenCV currently is the Linux build, and shouldn't need OpenCV to be installed. The rest of the builds are dynamically linked as of now, and I would thus recommend compiling from source on other platforms.   

To get the most recent build, use one of the following links, select the most recent successful build (green checkmark), and download the artifact:

 - [Linux x86_64](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions/workflows/rust-linux.yml)
 - [Raspberry Pi armv7](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions/workflows/rust-raspbian.yml)
 - [MacOS x86_64](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions/workflows/rust-macos.yml)
 - [MacOS arm64](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions/workflows/rust-macos-apple-silicon.yml)
 - [Windows x86_64](https://github.com/timothyhay256/Stochastic-Volumetric-LED-Display/actions/workflows/rust-windows.yml)

## Building from source
Please note that if you have a Debian based system (Raspbian included), MacOS system, or Windows, you probably don't want to deal with getting OpenCV properly installed and working, as it either involves building from source (Debian based), installing many disk heavy tools (MacOS), or just being a bit of a environment nightmare (Windows).  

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

To get started, you should have already flashed the microcontroller, and connected it via WiFi or serial to your system. You will probably want to test the connection speed with `svled speedtest`. You should be getting around 400 LEDs per second per serial controller. If you aren't, make sure you have all controller paths specified in `serial-port-paths` (and consider using the paths in `/dev/serial/by-id/` to preserve order) and set `use_queue` to true, or consider increasing `queue_size`. And if you are using UDP, expect significantly lower speeds.

Once you have confirmed the connection works, you should set up your cameras. Depending on your configuration, there is a couple of ways you can have these setup. The easiest option is to have two webcams, each perpendicular from each other, both pointing at the container. TODO: Finish  