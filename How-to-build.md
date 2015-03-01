# How to build?

Follow the redbearlab  [getting started blend micro guide](http://redbearlab.com/getting-started-blendmicro/).

**Shortcut**: 
- install [Arduino IDE 1.0.5](http://arduino.cc/en/Main/OldSoftwareReleases)
- manually patch the Arduino's main.cpp according to readbearlab [requirement step 6](http://redbearlab.com/getting-started-blendmicro/)


Then:

      $ git clone https://github.com/amoriello/trust-line.git
      $ cd trust-line
      $ mkdir build && cd build
      $ cmake .. && make upload


Don't forget to change the _src/token/CMakeList.txt_ **Token_PORT** variable to yours (@todo : should be configurable without editing this file).


The dependencies are cloned with the project (third_party directory), and built automatically thanks to [arduino-cmake](https://github.com/queezythegreat/arduino-cmake).