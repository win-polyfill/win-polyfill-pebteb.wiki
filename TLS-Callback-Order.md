* InLoadOrderModuleList: for DLL_THREAD_ATTACH

  `exe -> TlsFix -> FlsFix -> normal dlls`

* InInitializationOrderModuleList:

  `ntdll.dll -> TlsFix -> normal dlls -> FlsFix`


* DLL_THREAD_ATTACH order

  `TlsFix -> FlsFix -> normal dlls -> exe`

* DLL_THREAD_DETACH order

  `FlsFix -> normal dlls  -> TlsFix -> exe`
