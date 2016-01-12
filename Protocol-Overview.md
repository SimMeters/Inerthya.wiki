Protocol Overview

| whitecat pin  | PICkit 2 pin  |
| ------------- |:-------------:|
| P05 (MCLR)    | 1             |
| P14 (RB6)     | 5             |
| P15 (RB7)     | 4             |

-- Data Output Protocol Format (DOP) 10 Bytes Data
| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- |:-----:|
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

-- Data Input Protocol Format (DIP) 10 Bytes Data
| BYTE9    | BYTE8    | BYTE7   | BYTE6     | BYTE5        | BYTE4        | BYTE3 | BYTE2 | BYTE1 | BYTE0 |
| -------- | -------- | ------- | --------- | ------------ | ------------ | ----- | ----- | ----- | ----- |
| CAN_IDH  | CAN_IDL  | NODE_ID | DATA_TYPE | SERVICE_CODE | MESSAGE_CODE | DATA3 | DATA2 | DATA1 | DATA0 |

