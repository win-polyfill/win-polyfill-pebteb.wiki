| Offset (x86) | Offset (x64) | Definition                        | Versions       |                    |
|--------------|--------------|-----------------------------------|----------------|--------------------|
| 0x0708       |              | PVOID UserReserved [0x013B];      | 3.10 only      |                    |
| 0x0708       |              | PVOID UserReserved [3];           | 3.50 to 3.51   |                    |
| 0x0700       |              | PVOID UserReserved [5];           | 4.0 only       | next at 0xAC       |
| 0x06CC       | 0x0800       | ULONG_PTR Win32ClientInfo [0x3E]; | 5.0 and higher | previously at 0x44 |