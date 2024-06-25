# Fls
Fls 的实现只需在调用的时候响应就够了。无需依赖 thread_local 的分配，直接使用TEB实现，毕竟Fls比thread_local早出现

# 实现 thread_local
直接在DLL里面通过win-polyfill-override-dll.cpp 实现，这样win-polyfill.dll不需要暴露额外的API