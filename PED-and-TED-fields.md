This is for
* TLS
* FLS
* Futex(WaitOnAddress,WakeByAddressSingle)

目前只考虑 <10.0 的情况

* PEB < Win 10.0.0 (x86/x64)
  * PEB 使用offset 0x0FF0
  * PED还有很久才能填满一个Page

* TEB < Win 10.0.0 (x86)
  * TEB 使用offset 0x0FF8
  * 6.0尾部是0x0FF8+8
  * 6.1-6.3尾部是0x0FE4+4

* TEB < Win 10.0.0 (x64)
  * TEB 使用offset 0x1FF0;
  * 还有一段时间才能满两个Page

