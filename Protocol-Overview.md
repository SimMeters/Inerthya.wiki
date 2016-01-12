The protocol is based on 10-Bytes data chunks LITTLE ENDIAN for each ouptut and input event.

Every data comming from the simulation software is packed on the format specified on the DOP format table below. For the variables used following the CANAerospace Specification they will be used following the METRIC SYSTEM.

Data Output Protocol Format (DOP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

* CAN_IDH (High Byte of CANBus SFF ID)
* CAN_IDL (Low Byte of CANBus SFF ID)

Are based on the CANAerospace ID's or use extended ID's and specifies the ID (address) of device on the CANBus network where the packet will be delivered for example on the CANAerospace specification Indicated Aispeed are the ID 315 and are defined by the constant CA_INDICATED_AIRSPEED inside of inerthya.lua file

* NODE_ID

NODE_ID specifies the system that is sending the data from the table below, for example normal flight data like the Indicated Airspeed comes from the AHRS_SYSTEM.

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

* DATA_TYPE

Data type specifies the format of the output data for the payload, the table below shows the supported formats from the CANAerospace V1.7 specification. The actual implemented and most common used types are TYPE_FLOAT, TYPE_ULONG and TYPE_UCHAR4, for the sample of the Indicated Airspeed we will use TYPE_FLOAT and the payload will be encoded on the IEEE754 format.

| NAME         | VAL  |
| ------------ | ---- |
| TYPE_NODATA  | 0x00 |
| TYPE_ERROR   | 0x01 |
| TYPE_FLOAT   | 0x02 |
| TYPE_LONG    | 0x03 |
| TYPE_ULONG   | 0x04 |
| TYPE_BLONG   | 0x05 |
| TYPE_SHORT   | 0x06 |
| TYPE_USHORT  | 0x07 |
| TYPE_BSHORT  | 0x08 |
| TYPE_CHAR    | 0x09 |
| TYPE_UCHAR   | 0x0A |
| TYPE_BCHAR   | 0x0B |
| TYPE_SHORT2  | 0x0C |
| TYPE_USHORT2 | 0x0D |
| TYPE_BSHORT2 | 0x0E |
| TYPE_CHAR4   | 0x0F |
| TYPE_UCHAR4  | 0x10 |
| TYPE_BCHAR4  | 0x11 |
| TYPE_CHAR2   | 0x12 |
| TYPE_UCHAR2  | 0x13 |
| TYPE_BCHAR2  | 0x14 |
| TYPE_MEMID   | 0x15 |
| TYPE_CHKSUM  | 0x16 |
| TYPE_ACHAR   | 0x17 |
| TYPE_ACHAR2  | 0x18 |
| TYPE_ACHAR4  | 0x19 |
| TYPE_CHAR3   | 0x1A |
| TYPE_UCHAR3  | 0x1B |
| TYPE_BCHAR3  | 0x1C |
| TYPE_ACHAR3  | 0x1D |
| TYPE_DOUBLEH | 0x1E |
| TYPE_DOUBLEL | 0x1F |
| TYPE_RESVD   | 0x20 |
| TYPE_UDEF    | 0x64 | 

* SERVICE_CODE

Service code is extra payload data and in some case can be used for special function for example we can use it to inform the system from the main power status because is packed on each DOP can inform the different system about the status of some common or specific flags. On the table below we show the standard service codes.

| NAME | VAL  |
| ---- | ---- |
| SC0  | 0x00 |
| SC1  | 0x01 |
| SC2  | 0x02 |
| SC3  | 0x03 |
| SC4  | 0x04 |
| SC5  | 0x05 |
| SC6  | 0x06 |
| SC7  | 0x07 |
| SC8  | 0x08 |

* MESSAGE_CODE

MESSAGE_CODE is the number of the sent message and is a counter from 0 to 255 this assign a number for each DOP frame.

* DATA3, DATA2, DATA1, DATA0

DATA3-DATA0 it's the payload itself here we will encode based on the DATA_TYPE the information we will like to send to the CANBus system for example for Indicated Airspeed we will send the value of 123.456789 m/s this will be encoded on IEEE754 format like 0x42 0xF6 0xE9 0xE0.

Data Input Protocol Format (DIP) 10 Bytes Data

| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

WIP

