# CAN Bus
CAN bus is a broadcast bus, meaning any device can transmit any ID and there is no source / destination tracking. This firmware assumes a specific message ID scheme to implement a form of source / destination control.
There are 2 modes of operation:

## EFF - 29-bit Extended CAN addressing.
This mode is used for high level configuration of boards. Each board has a unique address generated from the SoC's UID. The first 28-bits of the CAN ExtId are formed from this UID. Bit 29 is used as a direction bit so that the server can send messages to the UID (and UID respond) without an ID conflict.

* Server -> Node bit 29 = 0
* Node -> Server bit 29 = 1

The Broadcast address 0x0fffffff may be used to send a message to all connected boards. For example to send a reset message and enumerate all UIDs (via the UID_INIT response).

In Ext mode, the command / response is part of the 8-byte data payload.

## SFF - 11-bit Standard CAN addressing.
This mode is used for node communication. Each node will have its StdId set using the UID mode above, and should represent the position of the board in the machine.
Bit 11 is used as a direction bit (as with Bit 29 above).

StdId's are masked to enable all 8 data bytes to be used for data transfer, thus reducing the chunking needed for streaming updates. Bit 11 is used as a direction bit (as with Bit 29 above). Bits 10-5 are used for the command bits with bits 4-1 being used for the node StdId.

This schema ensures that the host has absolute priority, followed by the ordered priority of the commands, followed finally by the node ID to prevent conflicts. For more information view the [Standard Flags/Masks](#standard-flagsmasks) and [Standard Messages](#standard-messages) sections.

# CAN Messages
CAN messages follow a well defined format consisting of an 11 bit (29 bit EFF) ID, 4 bit length field then up to 8 data bytes. For more information view the [Wikipedia CAN bus](https://en.wikipedia.org/wiki/CAN_bus#Frames).

## EFF messages
Name | Code | Len | Data | Description
-----|------|-----|------|------------
INIT | 0x0001 | 2 | None | Host: Request Init ACK <br> Node: Init complete / ACK
ADDR | 0x0100 | 3 | 8b<Node ID> | Host: Set the node address (truncated to 5 bits, 0x0 reserved) <br> Node: Node ID saved
RESET| 0xf5f5 | 2 | None | Host: Reset Node
ERROR | 0xffff | 2 | None | Node: A fatal error has occured on this node

## Standard Flags/Masks

Name | Value | Description
-----|-------|------------
NODE_FLAG | `0x0400` | All nodes are required to set this on all messages they send to ensure they loose arbitration to the host
COMMAND_MASK | `0x03F0` | All commands exist in bits 9-4 of the message ID
NODE_ID_MASK | `0x000F` | Host: Supply the ID of the node being contacted in this message. <br> Node: Supply the ID of the originating node. <br> `NODE_FLAG` is used to determine the origin of the message.
BROADCASE_FLAG | `0x000F` | Used to broadcast to all node simulantiously.

## Standard Messages

Name | Code | Len | Data | Description
-----|------|-----|------|------------
ALLSTOP         | `0x0000` | 0      | None | STOP ALL MOTORS IMMEDIATELY, disables drive output completely.˚
ALLSTART        | `0x0010` | 0      | None | Inverse of ALLSTOP, enables drive output 
RESERVED        | `0x0020` |        |  | 
UPDATE_INTERVAL | `0x0030` | 4/8    | `32b<sensor_update> ` <br> (`32b<accel_update>`) | Host: Set regular update interval in ms. Can send both together for efficiency . <br> Node: ACK (echo)
GET_POS         | `0x0040` | 0/8    | None <br> *or* <br> `16b<M1_position>` <br> `16b<M2_position>` <br> `16b<M3_position>` <br> `16b<M4_position>` | Host: request current position of all motors  <br> Node: provide `<position>` of M1-4
SET_POS         | `0x0050` | 8      | `16b<M1_position>` <br> `16b<M2_position>` <br> `16b<M3_position>` <br> `16b<M4_position>` | Host: set `<position>` of M1-4  <br> Node: ACK - echo command. <br> `16b` values represent the full range of travel from `0 - fully retracted` to `65535 - fully extended`
SET_SPEED       | `0x0060` | 4      | `8b<M1_speed> ` <br> `8b<M2_speed> ` <br> `8b<M3_speed> ` <br> `8b<M4_speed> ` | Host: set `<speed>` of M1-4  <br> Node: ACK - echo command.
HOME            | `0x0070` | 0      | None | Host: home all motors on node <br> Node: ACK - echo command. <br> Motors do not return to their original position upon completion
NVM_UPDATE      | `0x0080` | 0      | None | Host: Request a forced NVM write to flash  <br> Node: NVM write complete (include calibration complete)
NODE_SCAN_I2C   | `0x0090` | 0/2    | None <br> *or* <br> `8b<bus>` <br> `8b<device>` | Host: Request I2C scan 
I2C_READ        | `0x00A0` |        |  | Not yet implemented
I2C_WRITE       | `0x00B0` |        |  | Not yet implemented
ACCEL_UPDATE    | `0x0100` | 0/6    | None <br> *or* <br> `8b<x>` <br>  `8b<y>` <br>  `8b<z>` <br>  `8b<øx>` <br> `8b<øy>` <br>  `8b<øz>` | Not yet implemented  <br> Host: request for accelerometer update - no data  <br> Node: accelerometer data  for `<x,y,z>` raw data and angle in degrees
SENSOR_UPDATE   | `0x0110` | 0/8    | None <br> *or* <br> `32b<length` <br> `32b<CRC32>` <br> *or* <br> `8x8b<data` | Host: manually request for matrix sensor update - no data  <br> Node (1st frame): prepare host to receive <length> bytes of data with <CRC32> checksum. Should wait for host to echo data back as ACK (1)  <br> Node (stream): send data in 8x8b chunks until <length> is reached
RESET           | `0x03D0` | 0      | None | Reset a specific node.
VERSION         | `0x03E0` | 0/3/7  | Host: None <br> Node: Current version tag as either semvar (X.Y.Z) or git commit. Can also be `DEV` in the event of a local build for testing.

