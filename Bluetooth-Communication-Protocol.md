# Bluetooth Protocol
## Communication stream
Embeded Bluetooth 4.0 Chip (nRF8001) has a 15 bytes stack, so you can't send / read more than 15 bytes at a time.

Trustline and Trustline-app communicate using a custom length-based protocol to detect communication failure and avoid communication overlfow :
- Every command has a basic length of SecurityToken + Command Header = 34 bytes.
- Every command could have a complementary argument, which size is described in Command Header.

It's an easy protocol for easy tasks. Everyone is aware, at any time, of the remaining bytes it needs to read.

Actual configuration:
13 Bytes per burst, and the ack byte **does not count** in the send / receive counter.

### Protocol logic

```
// Example for sending 45 bytes (Basic command + 11  bytes long argument)
// Algo :
//    The receiver reads the first 34 bytes (Secuity Token + Command Header)
//    Then it read the Command Header Argument size and receive accordingly
//
//    The sender sends data by burst of 13 bytes, and wait for acks before
//    bursting again

  Sender            |         Receiver
  -------------------------------------
    13 bytes     ------>   read 13 bytes
    wait ack
      .
    receive ack  <------    send ack
    13 bytes     ------>    read 13 bytes  // a total of 26 bytes was exchanged, expecting 8 more for a Security Token + Command header
    wait ack
      .
    receive ack  <------    send ack
    13 bytes     ------>    read 8 bytes   // 34 bytes read : Acces Command.hdr.arg_size to know if there is more to read
    wait ack                read 5 bytes   // 8 + 5 bytes read (13) : sending ack
       .
    receive ack  <------    send ack
    6 bytes      ------>    read 6 bytes   // Command is now complete
```