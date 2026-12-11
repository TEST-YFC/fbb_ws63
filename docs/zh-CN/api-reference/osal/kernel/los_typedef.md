# LOS Type Definitions

LOS Type Definitions 模块定义 LiteOS 内核的基础数据类型别名与公共常量宏，覆盖各类位宽整数、布尔值、返回码与地址对齐常量。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_typedef.h"
```

## Type definitions

### UINT8 / INT8 <a id="typedef_uint8_int8"></a>

```c
typedef unsigned char           UINT8;
typedef signed char             INT8;
```

**使用说明**

8 位无符号/有符号整数类型别名。

### UINT16 / INT16 <a id="typedef_uint16_int16"></a>

```c
typedef unsigned short          UINT16;
typedef signed short            INT16;
```

**使用说明**

16 位无符号/有符号整数类型别名。

### UINT32 / INT32 <a id="typedef_uint32_int32"></a>

```c
typedef unsigned int            UINT32;
typedef signed int              INT32;
```

**使用说明**

32 位无符号/有符号整数类型别名。

### UINT64 / INT64 <a id="typedef_uint64_int64"></a>

```c
typedef unsigned long long      UINT64;
typedef signed long long        INT64;
```

**使用说明**

64 位无符号/有符号整数类型别名。

### UINTPTR / INTPTR <a id="typedef_uintptr_intptr"></a>

```c
typedef unsigned long           UINTPTR;
typedef signed long             INTPTR;
```

**使用说明**

指针宽度整数类型别名；32 位平台下为 unsigned int / signed int。

### size_t / ssize_t <a id="typedef_size_t_ssize_t"></a>

```c
typedef UINT64                  size_t;
typedef INT64                   ssize_t;
```

**使用说明**

容量与带符号容量类型别名；32 位平台下为 UINT32 / INT32。

### BOOL <a id="typedef_bool"></a>

```c
typedef size_t                  BOOL;
```

**使用说明**

布尔类型别名，配合 TRUE/FALSE 宏使用。

### Atomic / Atomic64 <a id="typedef_atomic_atomic64"></a>

```c
typedef volatile INT32          Atomic;
typedef volatile INT64          Atomic64;
```

**使用说明**

原子变量类型别名。

## Macros

### VOID <a id="VOID"></a>

```c
#define VOID                    void
```

### STATIC <a id="STATIC"></a>

```c
#define STATIC                  static
```

### FALSE <a id="FALSE"></a>

```c
#define FALSE                   0U
```

### TRUE <a id="TRUE"></a>

```c
#define TRUE                    1U
```

### NULL <a id="NULL"></a>

```c
#define NULL                    ((VOID *)0)
```

### YES <a id="YES"></a>

```c
#define YES                     1
```

### NO <a id="NO"></a>

```c
#define NO                      0
```

### OS_NULL_BYTE <a id="OS_NULL_BYTE"></a>

```c
#define OS_NULL_BYTE            ((UINT8)0xFF)
```

### OS_NULL_SHORT <a id="OS_NULL_SHORT"></a>

```c
#define OS_NULL_SHORT           ((UINT16)0xFFFF)
```

### OS_NULL_INT <a id="OS_NULL_INT"></a>

```c
#define OS_NULL_INT             ((UINT32)0xFFFFFFFF)
```

### LOS_OK <a id="LOS_OK"></a>

```c
#define LOS_OK                  0
```

### LOS_NOK <a id="LOS_NOK"></a>

```c
#define LOS_NOK                 1
```

### LOS_USED <a id="LOS_USED"></a>

```c
#define LOS_USED                1
```

### LOS_UNUSED <a id="LOS_UNUSED"></a>

```c
#define LOS_UNUSED              0
```

### OS_FAIL <a id="OS_FAIL"></a>

```c
#define OS_FAIL                 1
```

### OS_ERROR <a id="OS_ERROR"></a>

```c
#define OS_ERROR                (UINT32)(-1)
```

### OS_INVALID <a id="OS_INVALID"></a>

```c
#define OS_INVALID              (UINT32)(-1)
```

### LOSARC_ALIGNMENT <a id="LOSARC_ALIGNMENT"></a>

```c
#define LOSARC_ALIGNMENT        8
```

### LOSARC_P2ALIGNMENT <a id="LOSARC_P2ALIGNMENT"></a>

```c
#define LOSARC_P2ALIGNMENT      3
```
