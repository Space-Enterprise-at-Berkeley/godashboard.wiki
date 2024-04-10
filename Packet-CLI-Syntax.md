Each packet CLI command contains a destination, a packet ID, and optionally one or more fields. Each of these values is separated by a single space (make sure there are not multiple spaces).

# Destinations
| Destination | Description |
| --- | --- |
| `bcast` or `10.0.0.255` or `255` | Send the packet over broadcast. |
| `mcast` or `224.0.0.3` | Send the packet over multicast. |
| `<board>` | Send the packet to a specific board. `<board>` can be either the name of the board (e.g. `ac2`), the last chunk of its IP (e.g. `12`), or its entire IP (e.g. `10.0.0.12`). |
| `localhost/<board>` or `127.0.0.1/<board>` | Send the packet to localhost, adding additional metadata to make the dashboard interpret it as coming from `<board>`. This doesn't do true IP spoofing, but rather it adds extra fields that dashboard explicity treats as the source IP. |

# Packet IDs
Packet IDs are just a number.

# Fields
Each field is made of a number and its data type.
| Data Type | Suffix | Example |
| --- | --- | --- |
| float | `f` | `0.5f` |
| uint8 | `u8` | `62u8` |
| uint16 | `u16` | `21910u16` |
| uint32 | `u32` | `424385725u32` |

# Example Commands
**Do not just run these and assume they're correct. They are just examples of syntax. Packets and channels change, and this may not reflect the current state of things.**
* Open NOS GEMS: `ac2 100 0u8 4u8 0u32`
* Calibrate the second point of LC1 channel 2 to 100.0: `lc1 101 2u8 100.0f`
* Send a manual abort in coldflow mode: `bcast 133 2u8 0u8`