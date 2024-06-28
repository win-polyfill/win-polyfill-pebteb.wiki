## 使用说明 *done*
* 静态DLL链接至win-polyfill-override-dll.obj
* 动态DLL链接至win-polyfill-override-dll.obj
* 静态EXE链接至win-polyfill-override-exe.obj
* 动态EXE链接至win-polyfill-override-exe.obj

## 实现 thread_local *done*
直接在DLL里面通过win-polyfill-override-dll.cpp 实现，这样win-polyfill.dll不需要暴露额外的API
## Fls *TODO*
Fls 的实现只需在调用的时候响应就够了。无需依赖 thread_local 的分配，直接使用TEB实现，毕竟TEB比thread_local早出现
Win Vista以及以上可以借助操作系统提供的FlsAlloc来实现Fls Cakkback调用，这样确保位置比较早，与原始FlsCallback一致
XP 可以接用 exe 的 TLS-Callback(加载win-polyfill-tls.dll)来实现Fls Callback调用。
win-polyfill-tls.dll 非常小，

* TODO: 内存加载DLL还有些问题
* 考虑使用加锁的实现，更安全，目前的 Double Linked List 不一定安全

## Futex(WaitOnAddress,WakeByAddressSingle) *TODO*
直接使用PEB实现，确保全局共享

## 地址分配 *done*

目前只考虑 <10.0 的情况

* PEB any version (x86/x64)
  * PEB 使用offset 0x0FF0
  * PED还有很久才能填满一个Page

* TEB < Win 10.0.0 (x86)
  * TEB 使用offset 0x0FF8
  * 6.0尾部是0x0FF8+8
  * 6.1-6.3尾部是0x0FE4+4

* TEB = Win 10.0.0 (x86)
  * 使用 AddressOf(TxFsContext) - 0x0008
* TEB >= Win 11
  * TEB 超过4KB, 使用0x1FF0
  * https://www.vergiliusproject.com/kernels/x64/windows-11/21h2/_TEB32

* TEB any version (x64)
  * TEB 使用offset 0x1FF0;
  * 还有一段时间才能满两个Page

