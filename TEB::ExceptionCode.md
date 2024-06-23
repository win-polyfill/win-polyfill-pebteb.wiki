| Offset (x86)            | Offset (x64) | Definition                         | Versions        |
|-------------------------|--------------|------------------------------------|-----------------|
| 0x019C                  | 0x02B8       | UCHAR WorkingOnBehalfOfTicket [8]; | 1607 and higher |
| 0x01A4                  |              | PVOID Spare1;                      | 3.10 to 4.0     |
| 0x01A8                  |              | PVOID Spare2;                      | 3.10 to 3.51    |
| 0x01A8                  |              | LONG ExceptionCode;                | 4.0 only        |
| 0x01A4                  | 0x02C0       | LONG ExceptionCode;                | 5.0 and higher  |
|                         | 0x02C4       | UCHAR Padding0 [4];                | 6.3 and higher  |
