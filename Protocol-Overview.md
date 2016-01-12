Protocol Overview

The protocol is based on 10bytes data chunks for each ouptut and input event.

Every data comming from the simulation software is packed on the format specified on the DOP format table below.

Data Output Protocol Format (DOP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

* CAN_IDH
* CAN_IDL

Are based on the CANAerospace ID's or use extended ID's and specifies the ID (address) of device on the CANBus network where the packet will be delivered for example on the CANAerospace specification Indicated Aispeed are the ID 315 and are defined by the constant CA_INDICATED_AIRSPEED inside of inerthya.lua file




Data Input Protocol Format (DIP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

