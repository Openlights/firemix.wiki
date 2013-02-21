# FireMix Network Protocol

Mixer sources and sinks can be piped over a network (for example, to decouple the mixer from an output device, or to have a permanent mixer and transient sources such as guest laptops).

## Transport

Communications is via UDP.  At the moment, sink traffic is broadcast from the mixer on port 3020.  When source listening is implemented, the mixer will listen on port 3010.  External sources should address the mixer directly and not use broadcast.

## Protocol

The messages are a byte array following a simple format:

    <command> <data-length> <data>

`command` is 1 byte, `data-length` is 2 bytes (unsigned network-order), and there are `data-length` bytes of `data`.

## Commands
### Blackout
Command byte: `0x20`
Data length: 1
Data byte: Set to `0x01` to enable blackout, `0x00` to disable.



