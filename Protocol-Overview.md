Protocol Overview

The protocol is based on 10bytes data chunks for each ouptut and input event.

Every data comming from the simulation software is packed on the format specified on the DOP format table below.

Data Output Protocol Format (DOP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

* CAN_IDH (High Byte of CANBus SFF ID)
* CAN_IDL (Low Byte of CANBus SFF ID)

Are based on the CANAerospace ID's or use extended ID's and specifies the ID (address) of device on the CANBus network where the packet will be delivered for example on the CANAerospace specification Indicated Aispeed are the ID 315 and are defined by the constant CA_INDICATED_AIRSPEED inside of inerthya.lua file

* NODE_ID

NODE_ID specifies the system that is sending the data from the table below, for example normal flight data like the Indicated Airspeed comes from the ARHS_SYSTEM.

| NAME         | VAL  |
| ------------ | ---- |
| NODE_AHRS    | 0x01 |
| NODE_ADC     | 0x02 |
| NODE_VHF1    | 0x03 |
| NODE_VHF2    | 0x04 |
| NODE_NAVILS1 | 0x05 |
| NODE_NAVILS2 | 0x06 |
| NODE_ATC     | 0x07 |
| NODE_ADF     | 0x08 |
| NODE_GPS     | 0x0A |
| NODE_DME     | 0x0B |
| NODE_EMS     | 0x0C |
| NODE_ETS     | 0x0D |
| NODE_ES      | 0x0E |
| NODE_WCS     | 0x0F |



Data Input Protocol Format (DIP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

