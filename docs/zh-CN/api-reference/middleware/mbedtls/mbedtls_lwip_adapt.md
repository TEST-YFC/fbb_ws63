# MbedTLS LWIP Adapt

MbedTLS LWIP Adapt 模块提供 mbedtls 与 LWIP（Lightweight IP） 协议栈共同编译时的套接字适配宏，把标准 POSIX（Portable Operating System Interface） 套接字接口重定向到 lwip 等价实现。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/lwip_adapt.h"
```

## Macros

### read <a id="read"></a>

```c
#define read(fd, buf, count)    lwip_read(fd, buf, count)
```

### write <a id="write"></a>

```c
#define write(fd, buf, count)   lwip_write(fd, buf, count)
```

### select <a id="select"></a>

```c
#define select(nfds, readfds, writefds, exceptfds, timeout) \
    lwip_select(nfds, readfds, writefds, exceptfds, timeout)
```

### fcntl <a id="fcntl"></a>

```c
#define fcntl(fd, cmd, ...)     lwip_fcntl(fd, cmd, 0)
```

### close <a id="close"></a>

```c
#define close(fd)               lwip_close(fd)
```
