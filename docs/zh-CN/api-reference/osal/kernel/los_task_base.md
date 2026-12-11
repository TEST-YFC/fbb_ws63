# LOS Task Base

LOS Task Base 模块定义 LiteOS 内核任务控制块结构体与任务状态、任务标志位宏，是内核任务调度的基础数据结构。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/kernel/base/include/los_task_base.h"
```

## Structures

### LosTaskCB <a id="struct_lostaskcb"></a>

```c
typedef struct {
    VOID                *stackPointer;
    UINT16              taskStatus;
    UINT16              priority;
    UINT32              taskFlags : 31;
    UINT32              usrStack : 1;
    UINT32              stackSize;
    UINTPTR             topOfStack;
    UINT32              taskId;
    TSK_ENTRY_FUNC      taskEntry;
    VOID                *taskSem;
    VOID                *taskMux;
    VOID                *args;
    CHAR                *taskName;
    LOS_DL_LIST         pendList;
    SortLinkList        sortList;
    VOID                *msg;
    UINT32              priBitMap;
} LosTaskCB;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| stackPointer | VOID * | 任务栈指针 |
| taskStatus | UINT16 | 任务状态 |
| priority | UINT16 | 任务优先级 |
| taskFlags | UINT32 : 31 | 任务扩展标志 |
| usrStack | UINT32 : 1 | 用户栈标志（使用最高位） |
| stackSize | UINT32 | 任务栈大小 |
| topOfStack | UINTPTR | 任务栈顶 |
| taskId | UINT32 | 任务 ID |
| taskEntry | TSK_ENTRY_FUNC | 任务入口函数 |
| taskSem | VOID * | 任务持有的信号量 |
| taskMux | VOID * | 任务持有的互斥锁 |
| args | VOID * | 任务入口参数 |
| taskName | CHAR * | 任务名称 |
| pendList | LOS_DL_LIST | 任务挂起节点 |
| sortList | SortLinkList | 任务排序链表节点 |
| msg | VOID * | 队列分配的内存 |
| priBitMap | UINT32 | 记录任务优先级变化的位图，优先级不能大于 31 |

## Macros

### OS_TASK_FLAG_DETACHED <a id="OS_TASK_FLAG_DETACHED"></a>

```c
#define OS_TASK_FLAG_DETACHED                        0x0001U
```

### OS_TASK_FLAG_JOINABLE <a id="OS_TASK_FLAG_JOINABLE"></a>

```c
#define OS_TASK_FLAG_JOINABLE                        0x0000U
```

### OS_TASK_FLAG_SYSTEM <a id="OS_TASK_FLAG_SYSTEM"></a>

```c
#define OS_TASK_FLAG_SYSTEM                          0x0002U
```

### OS_TASK_STATUS_UNUSED <a id="OS_TASK_STATUS_UNUSED"></a>

```c
#define OS_TASK_STATUS_UNUSED                        0x0001U
```

### OS_TASK_STATUS_SUSPEND <a id="OS_TASK_STATUS_SUSPEND"></a>

```c
#define OS_TASK_STATUS_SUSPEND                       0x0002U
```

### OS_TASK_STATUS_READY <a id="OS_TASK_STATUS_READY"></a>

```c
#define OS_TASK_STATUS_READY                         0x0004U
```

### OS_TASK_STATUS_PEND <a id="OS_TASK_STATUS_PEND"></a>

```c
#define OS_TASK_STATUS_PEND                          0x0008U
```

### OS_TASK_STATUS_RUNNING <a id="OS_TASK_STATUS_RUNNING"></a>

```c
#define OS_TASK_STATUS_RUNNING                       0x0010U
```

### OS_TASK_STATUS_DELAY <a id="OS_TASK_STATUS_DELAY"></a>

```c
#define OS_TASK_STATUS_DELAY                         0x0020U
```

### OS_TASK_STATUS_TIMEOUT <a id="OS_TASK_STATUS_TIMEOUT"></a>

```c
#define OS_TASK_STATUS_TIMEOUT                       0x0040U
```

### OS_TASK_STATUS_PEND_TIME <a id="OS_TASK_STATUS_PEND_TIME"></a>

```c
#define OS_TASK_STATUS_PEND_TIME                     0x0080U
```

### OS_TASK_STATUS_ZOMBIE <a id="OS_TASK_STATUS_ZOMBIE"></a>

```c
#define OS_TASK_STATUS_ZOMBIE                        0x0100U
```

### OS_TASK_IS_EXIT <a id="OS_TASK_IS_EXIT"></a>

```c
#define OS_TASK_IS_EXIT                              (OS_TASK_STATUS_ZOMBIE | OS_TASK_STATUS_UNUSED)
```
