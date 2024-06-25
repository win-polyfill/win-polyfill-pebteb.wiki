目前只考虑 <10.0 的情况

* PEB < Win 10.0.0 (x86/x64)
  * PEB 使用offset 0xFF0
  * PED还有很久才能填满一个Page

* TEB < Win 10.0.0 (x86)
  * TEB 使用offset 0xFF8
  * 6.0尾部是0x0FF0+8
  * 6.1-6.3尾部是0x0FE4+4

* TEB < Win 10.0.0 (x64)
  * TEB 使用offset 0x1FF8;
  * 还有一段时间才能满两个Page

