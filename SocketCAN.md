In order to communicate using the CAN bus, the Linux [SocketCAN](https://www.kernel.org/doc/Documentation/networking/can.txt) library is used.

# Initialisation
## Enable the CAN overlay

### uEnv
Modern versions of debian use uboot overlays to modify the pin mapping.

```
# /boot/uEnv.txt
#uboot_overlay_addr4=/lib/firmware/<file4>.dtbo
uboot_overlay_addr4=/lib/firmware/BB-CAN1-00A0.dtbo
```

### capemgr (deprecated)
``` 
# /etc/default/capemgr
#CAPE=BB-UART1,BB-I2C1,BB-UART2 
CAPE=BB-CAN1
```

## Bring up the CAN bus
`ip link set can0 type can bitrate 1000000 triple-sampling on ifconfig can0 up`

## Dump all data on the bus
`candump can0`

# Usage Notes
A CAN socket is accessed using the standard unix read/write commands passing a `byte[]` between 8 and 16 bytes in length. The exact format is described in [`<linux/can.h>`](https://github.com/linux-can/can-utils/blob/master/include/linux/can.h).

## `byte[]` format
The exact format is defined in [`<linux/can.h> struct can_frame`](https://github.com/linux-can/can-utils/blob/c5fd57df344710cbe7363079504de5d6f6a2e79d/include/linux/can.h#L93), however for a quick reference, the order is as follows.

* frame[0:4] - CAN ID + EFF/RTR/ERR flags ([`<linux/can.h> typedef __u32 canid_t`](https://github.com/linux-can/can-utils/blob/c5fd57df344710cbe7363079504de5d6f6a2e79d/include/linux/can.h#L64))
	* bit 0-28	: CAN identifier (11/29 bit) ([CAN Protocol](https://github.com/CodedInternet/godynastat/wiki/CAN-Protocol))
	* bit 29	: error message frame flag (0 = data frame, 1 = error message)
	* bit 30	: remote transmission request flag (1 = rtr frame)
	* bit 31	: frame format flag (0 = standard 11 bit, 1 = extended 29 bit)
* frame[4] - frame payload length
* frame[8:8+len] - data

It seems counter intuative that a CAN identifer is 11/29 bits, with the 12 bit setting EFF on the wire, yet SocketCAN request bit 31 for EFF, yet the library takes care of this internally. All the user needs to do is `COMPOSITE_CAN_ID | CAN_EFF_FLAG | ...` ([`<linux/can.h> #define CAN_EFF_FLAG`](https://github.com/linux-can/can-utils/blob/c5fd57df344710cbe7363079504de5d6f6a2e79d/include/linux/can.h#L55
))
