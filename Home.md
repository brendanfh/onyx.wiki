# The Onyx Programming Language

## Project Goals
This project was started for me to learn the ins and outs of compiler and programming language design.
I do not intend for this language to be used for anything "professional".
It is purely for me to learn and experiment with compiler architecture.
To that end, I believe I have made a considerable amount of progress towards a "real" and "professional" programming language.

## Getting Started
Currently, the Onyx compiler is only supported on Linux. This is due to no reason other than me running solely Linux and not having access to a Windows or MacOS system. I suspect it would work on the Windows Subsystem for Linux, but I have not tested that. If would gladly accept a pull request adding compilation support to other platforms.

First, get the Onyx source code from either the [Releases](https://github.com/brendanfh/onyx/releases) page, or cloning the latest master branch using:
```
$ git clone https://github.com/brendanfh/onyx.git
```

Then compile and install everything. You may also need to create the `build` folder.
```
$ mkdir -p build && sudo make clean install
```