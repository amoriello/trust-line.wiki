# How to build?

**Shortcut**: 
- install [Arduino IDE 1.6.6]

Then:

      $ git clone --recursive https://github.com/amoriello/trust-line.git
      $ cd trust-line/src/token
      $ make
      $ make upload


The dependencies are cloned with the project (third_party directory)


# Build env (ave-gcc, binutils, ave-libc, avrdude)

Refer to this [guide](https://github.com/ladislas/Bare-Arduino-Project/blob/master/INSTALL.md)