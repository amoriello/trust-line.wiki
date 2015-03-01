#How to test (debug / check)

### Communication Channels
Token talks to the master (phone) using a protocol (see _src/communication/protocol_*)

The protocol itself uses a channel to communicate. Current source code contains two different channels:
- bluetooth 4.0 (ble) using RedBearLab library _src/communication/ble.{h,cc}_
- serial using Arduino library _src/communication/serial.{h,cc}_

They both implement the protocol static interface, so that they can be used as channel.

You can either use ble channel or serial channel to communicate with the token.
This behavior is statically defined by the presence or absence of _USE_SERIAL_COM_ define.


### Logging
Two logging sinks exist behind the TLOG(...) macro-function _src/log.h_:
- serial _src/log/ble.{h,cc}_
- LCD _src/log/lcd.{h,cc}_

You can statically define which one you want to use by the presence or absence of the _USE_LCD_LOGGER_ define.

The lcd sink is useful when you communicate with the token using serial channel (see **Communication Channel**). Using both serial as log sink and communication channel will lead to undefined communication and log behavior.


### Useful defines
- USE_SERIAL_COM use serial channel instead of bluetooth
- USE_LCD_LOGGER use LCD sink logger instead of serial one
- TEST_RESET_ON_START computes new keys and consider as not paired at startup (for test purpose)
- TEST_NO_KEYBOARD do not build with keyboard support (for test purpose)


### Good to know
With the correct combinaison of defines, it is possible to play with the protocol implementation and cryptographic stuff with a simple Arduino uno (but you won't have keyboard capacity).