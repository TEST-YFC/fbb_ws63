# LOS Tick

LOS Tick 模块提供 LiteOS 内核的系统时钟与节拍接口，覆盖 Tick 计数查询、节拍与毫秒/纳秒换算、CPU 周期读取与忙等延时，并定义系统时钟频率与节拍率变量、错误码宏。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [LOS_TickCountGet](#los_tickcountget) | 获取自系统启动以来的 Tick 数量 |
| [LOS_CyclePerTickGet](#los_cyclepertickget) | 获取一个 Tick 对应的时钟周期数 |
| [LOS_Tick2MS](#los_tick2ms) | 把 Tick 数转换为毫秒数 |
| [LOS_MS2Tick](#los_ms2tick) | 把毫秒数转换为 Tick 数 |
| [LOS_GetCpuCycle](#los_getcpucycle) | 获取当前 CPU 周期计数 |
| [LOS_CurrNanosec](#los_currnanosec) | 获取当前系统时间，单位：ns |
| [LOS_Udelay](#los_udelay) | 微秒级忙等延时 |
| [LOS_Mdelay](#los_mdelay) | 毫秒级忙等延时 |

## Functions

### LOS_TickCountGet <a id="los_tickcountget"></a>

```c
UINT64 LOS_TickCountGet(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 获取自系统启动以来经过的 Tick 数量。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**返回值**

- 返回类型：UINT64

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 自系统启动以来的 Tick 数量 | - |

### LOS_CyclePerTickGet <a id="los_cyclepertickget"></a>

```c
UINT32 LOS_CyclePerTickGet(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 获取一个 Tick 对应的 CPU 时钟周期数。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**返回值**

- 返回类型：UINT32

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 每个 Tick 的时钟周期数 | - |

### LOS_Tick2MS <a id="los_tick2ms"></a>

```c
UINT32 LOS_Tick2MS(UINT32 tick)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 把 Tick 数量换算为对应的毫秒数。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| tick | UINT32 | Tick 数量 | - |

**返回值**

- 返回类型：UINT32

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 对应的毫秒数 | - |

### LOS_MS2Tick <a id="los_ms2tick"></a>

```c
UINT32 LOS_MS2Tick(UINT32 millisec)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 把毫秒数换算为对应的 Tick 数量。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| millisec | UINT32 | 毫秒数 | - |

**返回值**

- 返回类型：UINT32

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 对应的 Tick 数量 | - |

### LOS_GetCpuCycle <a id="los_getcpucycle"></a>

```c
VOID LOS_GetCpuCycle(UINT32 *puwCntHi, UINT32 *puwCntLo)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 获取当前 CPU 周期计数，64 位结果拆分为高低两个 32 位值输出。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| puwCntHi | UINT32 * | 周期计数高 32 位出参指针 | 不为NULL |
| puwCntLo | UINT32 * | 周期计数低 32 位出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| puwCntHi | UINT32 * | 周期计数高 32 位 |
| puwCntLo | UINT32 * | 周期计数低 32 位 |

### LOS_CurrNanosec <a id="los_currnanosec"></a>

```c
UINT64 LOS_CurrNanosec(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 获取当前系统时间，单位：ns。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**返回值**

- 返回类型：UINT64

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 当前系统时间，单位：ns | - |

### LOS_Udelay <a id="los_udelay"></a>

```c
VOID LOS_Udelay(UINT32 usecs)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 微秒级忙等延时，延时期间占用 CPU。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| usecs | UINT32 | 延时时长，单位：us | - |

### LOS_Mdelay <a id="los_mdelay"></a>

```c
VOID LOS_Mdelay(UINT32 msecs)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/include/los_tick.h"
```

**功能说明**

- 毫秒级忙等延时，延时期间占用 CPU。

**前置条件**

- LiteOS 内核已完成 Tick 模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| msecs | UINT32 | 延时时长，单位：ms | - |

## Structures

### SYS_TIME_S <a id="struct_sys_time_s"></a>

```c
typedef struct {
    UINT16 uwYear;
    UINT8 ucMonth;
    UINT8 ucDay;
    UINT8 ucHour;
    UINT8 ucMinute;
    UINT8 ucSecond;
    UINT8 ucWeek;
} SYS_TIME_S;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| uwYear | UINT16 | 年 |
| ucMonth | UINT8 | 月 |
| ucDay | UINT8 | 日 |
| ucHour | UINT8 | 时 |
| ucMinute | UINT8 | 分 |
| ucSecond | UINT8 | 秒 |
| ucWeek | UINT8 | 星期 |
