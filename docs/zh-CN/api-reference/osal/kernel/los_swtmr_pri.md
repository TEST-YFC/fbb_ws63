# LOS Software Timer

LOS Software Timer 模块声明 LiteOS 内核软件定时器的内部管理接口，覆盖定时器任务判定、定时器校验、定时器模块初始化、超时扫描与定时器任务入口。这些接口属内核私有实现面，供内核调度与调试路径调用。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [IsSwtmrTask](#isswtmrtask) | 判断指定任务是否为软件定时器任务 |
| [OsSwtmrIdVerify](#osswtmridverify) | 校验定时器 ID 并返回定时器控制块 |
| [OsSwtmrInit](#osswtmrinit) | 初始化软件定时器模块 |
| [OsSwtmrScan](#osswtmrscan) | 扫描到期的软件定时器 |
| [OsSwtmrTask](#osswtmrtask) | 软件定时器任务入口函数 |

## Functions

### IsSwtmrTask <a id="isswtmrtask"></a>

```c
BOOL IsSwtmrTask(UINT32 taskId)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

**功能说明**

- 判断指定任务 ID 对应的任务是否为软件定时器任务。

**前置条件**

- LiteOS 内核已完成任务模块初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| taskId | UINT32 | 任务 ID | - |

**返回值**

- 返回类型：BOOL

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| TRUE/1 | 是软件定时器任务 | 任务 ID 匹配定时器任务 |
| FALSE/0 | 不是软件定时器任务 | 其他任务 |

### OsSwtmrIdVerify <a id="osswtmridverify"></a>

```c
LosSwtmrCB *OsSwtmrIdVerify(UINT16 swtmrId)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

**功能说明**

- 校验定时器 ID 的合法性，合法时返回对应的定时器控制块指针。

**前置条件**

- 软件定时器模块已通过[OsSwtmrInit](#osswtmrinit)初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| swtmrId | UINT16 | 定时器 ID | - |

**返回值**

- 返回类型：LosSwtmrCB *

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| NULL | 定时器 ID 非法 | ID 超出已创建范围 |
| Other | 对应的定时器控制块指针 | ID 合法 |

### OsSwtmrInit <a id="osswtmrinit"></a>

```c
UINT32 OsSwtmrInit(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

**功能说明**

- 初始化软件定时器模块，创建定时器队列与定时器任务。

**前置条件**

- LiteOS 内核已启动。

**返回值**

- 返回类型：UINT32

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| LOS_OK：0 | 初始化成功 | 队列与任务创建成功 |
| Other | 其他错误码 | 初始化失败 |

### OsSwtmrScan <a id="osswtmrscan"></a>

```c
VOID OsSwtmrScan(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

**功能说明**

- 扫描到期的软件定时器并触发其超时处理。

**前置条件**

- 软件定时器模块已通过[OsSwtmrInit](#osswtmrinit)初始化；由内核 Tick 处理路径调用。

### OsSwtmrTask <a id="osswtmrtask"></a>

```c
VOID OsSwtmrTask(VOID)
```

**声明头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_swtmr_pri.h"
```

**功能说明**

- 软件定时器任务入口函数，处理定时器超时回调的调度执行。

**前置条件**

- 软件定时器模块已通过[OsSwtmrInit](#osswtmrinit)初始化；由定时器任务调用。

## Structures

### LosSwtmrCB <a id="struct_losswtmrcb"></a>

```c
typedef struct {
    SortLinkList sortList;
    UINT8 state;
    UINT8 mode;
    UINT8 overrun;
    UINT8 inProcess;
    UINT16 timerId;
    UINT32 interval;
    UINT32 expiry;
    UINTPTR arg;
    SWTMR_PROC_FUNC handler;
} LosSwtmrCB;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| sortList | SortLinkList | 排序链表节点 |
| state | UINT8 | 定时器状态 |
| mode | UINT8 | 定时器模式 |
| overrun | UINT8 | 超时次数 |
| inProcess | UINT8 | 是否处理中 |
| timerId | UINT16 | 定时器 ID |
| interval | UINT32 | 定时周期 |
| expiry | UINT32 | 到期时间 |
| arg | UINTPTR | 回调参数 |
| handler | SWTMR_PROC_FUNC | 超时处理函数 |
