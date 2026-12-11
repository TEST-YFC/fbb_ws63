# MbedTLS Crypto Type

MbedTLS Crypto Type 模块定义硬件加固密码适配层的基础数据类型别名与公共常量宏，覆盖布尔值、各类位宽整数、句柄、地址类型等基础类型定义。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_crypto_type.h"
```

## Type definitions

### td_bool <a id="typedef_td_bool"></a>

```c
typedef td_u8 td_bool;
```

**使用说明**

布尔类型别名，配合 TD_TRUE/TD_FALSE 宏使用。

### td_handle <a id="typedef_td_handle"></a>

```c
typedef td_u32 td_handle;
```

**使用说明**

句柄类型别名。

### td_pbyte <a id="typedef_td_pbyte"></a>

```c
typedef td_byte* td_pbyte;
```

**使用说明**

字节缓冲区指针类型别名。

### td_uintptr_t <a id="typedef_td_uintptr_t"></a>

```c
typedef uintptr_t td_uintptr_t;
```

**使用说明**

指针型整数类型别名。

### td_phys_addr_t <a id="typedef_td_phys_addr_t"></a>

```c
typedef unsigned int td_phys_addr_t;
```

**使用说明**

物理地址类型别名；64 位平台下为 unsigned long long。

### td_virt_addr_t <a id="typedef_td_virt_addr_t"></a>

```c
typedef unsigned int td_virt_addr_t;
```

**使用说明**

虚拟地址类型别名；64 位平台下为 unsigned long long。

## Macros

### TD_NULL <a id="TD_NULL"></a>

```c
#define TD_NULL             NULL
```

### TD_NULL_PTR <a id="TD_NULL_PTR"></a>

```c
#define TD_NULL_PTR         TD_NULL
```

### TD_FALSE <a id="TD_FALSE"></a>

```c
#define TD_FALSE 0
```

### TD_TRUE <a id="TD_TRUE"></a>

```c
#define TD_TRUE  1
```

### TD_SUCCESS <a id="TD_SUCCESS"></a>

```c
#define TD_SUCCESS              0
```
