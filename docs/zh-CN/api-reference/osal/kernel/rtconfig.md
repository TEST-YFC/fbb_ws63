# RT-Config

RT-Config 模块定义 WS63 目标的 LiteOS 内核编译配置宏，覆盖调度器、内存管理、任务与定时器等内核组件的使能开关与参数取值。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/targets/ws63/include/rtconfig.h"
```

## Macros

### RT_NAME_MAX <a id="RT_NAME_MAX"></a>

```c
#define RT_NAME_MAX 20
```

### RT_CPUS_NR <a id="RT_CPUS_NR"></a>

```c
#define RT_CPUS_NR 1
```

### RT_ALIGN_SIZE <a id="RT_ALIGN_SIZE"></a>

```c
#define RT_ALIGN_SIZE 8
```

### RT_THREAD_PRIORITY_32 <a id="RT_THREAD_PRIORITY_32"></a>

```c
#define RT_THREAD_PRIORITY_32
```

### RT_THREAD_PRIORITY_MAX <a id="RT_THREAD_PRIORITY_MAX"></a>

```c
#define RT_THREAD_PRIORITY_MAX 32
```

### RT_TICK_PER_SECOND <a id="RT_TICK_PER_SECOND"></a>

```c
#define RT_TICK_PER_SECOND 100
```

### RT_USING_OVERFLOW_CHECK <a id="RT_USING_OVERFLOW_CHECK"></a>

```c
#define RT_USING_OVERFLOW_CHECK
```

### RT_USING_HOOK <a id="RT_USING_HOOK"></a>

```c
#define RT_USING_HOOK
```

### RT_HOOK_USING_FUNC_PTR <a id="RT_HOOK_USING_FUNC_PTR"></a>

```c
#define RT_HOOK_USING_FUNC_PTR
```

### RT_USING_IDLE_HOOK <a id="RT_USING_IDLE_HOOK"></a>

```c
#define RT_USING_IDLE_HOOK
```

### RT_IDLE_HOOK_LIST_SIZE <a id="RT_IDLE_HOOK_LIST_SIZE"></a>

```c
#define RT_IDLE_HOOK_LIST_SIZE 4
```

### IDLE_THREAD_STACK_SIZE <a id="IDLE_THREAD_STACK_SIZE"></a>

```c
#define IDLE_THREAD_STACK_SIZE 256
```

### RT_USING_TIMER_SOFT <a id="RT_USING_TIMER_SOFT"></a>

```c
#define RT_USING_TIMER_SOFT
```

### RT_TIMER_THREAD_PRIO <a id="RT_TIMER_THREAD_PRIO"></a>

```c
#define RT_TIMER_THREAD_PRIO 4
```

### RT_TIMER_THREAD_STACK_SIZE <a id="RT_TIMER_THREAD_STACK_SIZE"></a>

```c
#define RT_TIMER_THREAD_STACK_SIZE 512
```

### RT_USING_DEBUG <a id="RT_USING_DEBUG"></a>

```c
#define RT_USING_DEBUG
```

### RT_DEBUGING_COLOR <a id="RT_DEBUGING_COLOR"></a>

```c
#define RT_DEBUGING_COLOR
```

### RT_DEBUGING_CONTEXT <a id="RT_DEBUGING_CONTEXT"></a>

```c
#define RT_DEBUGING_CONTEXT
```

### RT_USING_SEMAPHORE <a id="RT_USING_SEMAPHORE"></a>

```c
#define RT_USING_SEMAPHORE
```

### RT_USING_MUTEX <a id="RT_USING_MUTEX"></a>

```c
#define RT_USING_MUTEX
```

### RT_USING_EVENT <a id="RT_USING_EVENT"></a>

```c
#define RT_USING_EVENT
```

### RT_USING_MAILBOX <a id="RT_USING_MAILBOX"></a>

```c
#define RT_USING_MAILBOX
```

### RT_USING_MESSAGEQUEUE <a id="RT_USING_MESSAGEQUEUE"></a>

```c
#define RT_USING_MESSAGEQUEUE
```

### RT_USING_MEMHEAP <a id="RT_USING_MEMHEAP"></a>

```c
#define RT_USING_MEMHEAP
```

### RT_USING_MEMPOOL <a id="RT_USING_MEMPOOL"></a>

```c
#define RT_USING_MEMPOOL
```

### RT_USING_SMALL_MEM <a id="RT_USING_SMALL_MEM"></a>

```c
#define RT_USING_SMALL_MEM
```

### RT_USING_SMALL_MEM_AS_HEAP <a id="RT_USING_SMALL_MEM_AS_HEAP"></a>

```c
#define RT_USING_SMALL_MEM_AS_HEAP
```

### RT_USING_HEAP <a id="RT_USING_HEAP"></a>

```c
#define RT_USING_HEAP
```

### RT_USING_DEVICE <a id="RT_USING_DEVICE"></a>

```c
#define RT_USING_DEVICE
```

### RT_USING_CONSOLE <a id="RT_USING_CONSOLE"></a>

```c
#define RT_USING_CONSOLE
```

### RT_CONSOLEBUF_SIZE <a id="RT_CONSOLEBUF_SIZE"></a>

```c
#define RT_CONSOLEBUF_SIZE 128
```

### RT_CONSOLE_DEVICE_NAME <a id="RT_CONSOLE_DEVICE_NAME"></a>

```c
#define RT_CONSOLE_DEVICE_NAME "uart2"
```

### RT_VER_NUM <a id="RT_VER_NUM"></a>

```c
#define RT_VER_NUM 0x50100
```

### RT_BACKTRACE_LEVEL_MAX_NR <a id="RT_BACKTRACE_LEVEL_MAX_NR"></a>

```c
#define RT_BACKTRACE_LEVEL_MAX_NR 32
```

### RT_USING_HW_ATOMIC <a id="RT_USING_HW_ATOMIC"></a>

```c
#define RT_USING_HW_ATOMIC
```

### RT_USING_TINY_FFS <a id="RT_USING_TINY_FFS"></a>

```c
#define RT_USING_TINY_FFS
```

### RT_USING_COMPONENTS_INIT <a id="RT_USING_COMPONENTS_INIT"></a>

```c
#define RT_USING_COMPONENTS_INIT
```

### RT_USING_MSH <a id="RT_USING_MSH"></a>

```c
#define RT_USING_MSH
```

### FINSH_USING_MSH <a id="FINSH_USING_MSH"></a>

```c
#define FINSH_USING_MSH
```

### FINSH_THREAD_NAME <a id="FINSH_THREAD_NAME"></a>

```c
#define FINSH_THREAD_NAME "tshell"
```

### FINSH_THREAD_PRIORITY <a id="FINSH_THREAD_PRIORITY"></a>

```c
#define FINSH_THREAD_PRIORITY 20
```

### FINSH_THREAD_STACK_SIZE <a id="FINSH_THREAD_STACK_SIZE"></a>

```c
#define FINSH_THREAD_STACK_SIZE 4096
```

### FINSH_USING_HISTORY <a id="FINSH_USING_HISTORY"></a>

```c
#define FINSH_USING_HISTORY
```

### FINSH_HISTORY_LINES <a id="FINSH_HISTORY_LINES"></a>

```c
#define FINSH_HISTORY_LINES 5
```

### FINSH_USING_SYMTAB <a id="FINSH_USING_SYMTAB"></a>

```c
#define FINSH_USING_SYMTAB
```

### FINSH_CMD_SIZE <a id="FINSH_CMD_SIZE"></a>

```c
#define FINSH_CMD_SIZE 80
```

### MSH_USING_BUILT_IN_COMMANDS <a id="MSH_USING_BUILT_IN_COMMANDS"></a>

```c
#define MSH_USING_BUILT_IN_COMMANDS
```

### FINSH_USING_DESCRIPTION <a id="FINSH_USING_DESCRIPTION"></a>

```c
#define FINSH_USING_DESCRIPTION
```

### FINSH_ARG_MAX <a id="FINSH_ARG_MAX"></a>

```c
#define FINSH_ARG_MAX 10
```

### FINSH_USING_OPTION_COMPLETION <a id="FINSH_USING_OPTION_COMPLETION"></a>

```c
#define FINSH_USING_OPTION_COMPLETION
```

### RT_USING_DFS <a id="RT_USING_DFS"></a>

```c
#define RT_USING_DFS
```

### DFS_USING_POSIX <a id="DFS_USING_POSIX"></a>

```c
#define DFS_USING_POSIX
```

### DFS_USING_WORKDIR <a id="DFS_USING_WORKDIR"></a>

```c
#define DFS_USING_WORKDIR
```

### DFS_FD_MAX <a id="DFS_FD_MAX"></a>

```c
#define DFS_FD_MAX 16
```

### RT_USING_DFS_V1 <a id="RT_USING_DFS_V1"></a>

```c
#define RT_USING_DFS_V1
```

### DFS_FILESYSTEMS_MAX <a id="DFS_FILESYSTEMS_MAX"></a>

```c
#define DFS_FILESYSTEMS_MAX 4
```

### DFS_FILESYSTEM_TYPES_MAX <a id="DFS_FILESYSTEM_TYPES_MAX"></a>

```c
#define DFS_FILESYSTEM_TYPES_MAX 4
```

### RT_USING_DFS_ELMFAT <a id="RT_USING_DFS_ELMFAT"></a>

```c
#define RT_USING_DFS_ELMFAT
```

### RT_DFS_ELM_CODE_PAGE <a id="RT_DFS_ELM_CODE_PAGE"></a>

```c
#define RT_DFS_ELM_CODE_PAGE 437
```

### RT_DFS_ELM_WORD_ACCESS <a id="RT_DFS_ELM_WORD_ACCESS"></a>

```c
#define RT_DFS_ELM_WORD_ACCESS
```

### RT_DFS_ELM_USE_LFN_3 <a id="RT_DFS_ELM_USE_LFN_3"></a>

```c
#define RT_DFS_ELM_USE_LFN_3
```

### RT_DFS_ELM_USE_LFN <a id="RT_DFS_ELM_USE_LFN"></a>

```c
#define RT_DFS_ELM_USE_LFN 3
```

### RT_DFS_ELM_LFN_UNICODE_0 <a id="RT_DFS_ELM_LFN_UNICODE_0"></a>

```c
#define RT_DFS_ELM_LFN_UNICODE_0
```

### RT_DFS_ELM_LFN_UNICODE <a id="RT_DFS_ELM_LFN_UNICODE"></a>

```c
#define RT_DFS_ELM_LFN_UNICODE 0
```

### RT_DFS_ELM_MAX_LFN <a id="RT_DFS_ELM_MAX_LFN"></a>

```c
#define RT_DFS_ELM_MAX_LFN 255
```

### RT_DFS_ELM_DRIVES <a id="RT_DFS_ELM_DRIVES"></a>

```c
#define RT_DFS_ELM_DRIVES 2
```

### RT_DFS_ELM_MAX_SECTOR_SIZE <a id="RT_DFS_ELM_MAX_SECTOR_SIZE"></a>

```c
#define RT_DFS_ELM_MAX_SECTOR_SIZE 512
```

### RT_DFS_ELM_REENTRANT <a id="RT_DFS_ELM_REENTRANT"></a>

```c
#define RT_DFS_ELM_REENTRANT
```

### RT_DFS_ELM_MUTEX_TIMEOUT <a id="RT_DFS_ELM_MUTEX_TIMEOUT"></a>

```c
#define RT_DFS_ELM_MUTEX_TIMEOUT 3000
```

### RT_USING_DEVICE_IPC <a id="RT_USING_DEVICE_IPC"></a>

```c
#define RT_USING_DEVICE_IPC
```

### RT_UNAMED_PIPE_NUMBER <a id="RT_UNAMED_PIPE_NUMBER"></a>

```c
#define RT_UNAMED_PIPE_NUMBER 64
```

### RT_USING_SERIAL <a id="RT_USING_SERIAL"></a>

```c
#define RT_USING_SERIAL
```

### RT_USING_SERIAL_V1 <a id="RT_USING_SERIAL_V1"></a>

```c
#define RT_USING_SERIAL_V1
```

### RT_SERIAL_USING_DMA <a id="RT_SERIAL_USING_DMA"></a>

```c
#define RT_SERIAL_USING_DMA
```

### RT_SERIAL_RB_BUFSZ <a id="RT_SERIAL_RB_BUFSZ"></a>

```c
#define RT_SERIAL_RB_BUFSZ 64
```

### RT_USING_PIN <a id="RT_USING_PIN"></a>

```c
#define RT_USING_PIN
```

### RT_LIBC_USING_LIGHT_TZ_DST <a id="RT_LIBC_USING_LIGHT_TZ_DST"></a>

```c
#define RT_LIBC_USING_LIGHT_TZ_DST
```

### RT_LIBC_TZ_DEFAULT_HOUR <a id="RT_LIBC_TZ_DEFAULT_HOUR"></a>

```c
#define RT_LIBC_TZ_DEFAULT_HOUR 8
```

### RT_LIBC_TZ_DEFAULT_MIN <a id="RT_LIBC_TZ_DEFAULT_MIN"></a>

```c
#define RT_LIBC_TZ_DEFAULT_MIN 0
```

### RT_LIBC_TZ_DEFAULT_SEC <a id="RT_LIBC_TZ_DEFAULT_SEC"></a>

```c
#define RT_LIBC_TZ_DEFAULT_SEC 0
```

### NETDEV_USING_PING <a id="NETDEV_USING_PING"></a>

```c
#define NETDEV_USING_PING
```

### IP_SOF_BROADCAST <a id="IP_SOF_BROADCAST"></a>

```c
#define IP_SOF_BROADCAST 1
```

### IP_SOF_BROADCAST_RECV <a id="IP_SOF_BROADCAST_RECV"></a>

```c
#define IP_SOF_BROADCAST_RECV 1
```

### RT_KLIBC_USING_LIBC_VSNPRINTF <a id="RT_KLIBC_USING_LIBC_VSNPRINTF"></a>

```c
#define RT_KLIBC_USING_LIBC_VSNPRINTF
```

### RT_KLIBC_USING_LIBC_VSSCANF <a id="RT_KLIBC_USING_LIBC_VSSCANF"></a>

```c
#define RT_KLIBC_USING_LIBC_VSSCANF
```

### LOG_TAG <a id="LOG_TAG"></a>

```c
#define LOG_TAG "example"
```

### RT_USING_ULOG <a id="RT_USING_ULOG"></a>

```c
#define RT_USING_ULOG
```

### ULOG_OUTPUT_LVL_D <a id="ULOG_OUTPUT_LVL_D"></a>

```c
#define ULOG_OUTPUT_LVL_D
```

### ULOG_OUTPUT_LVL <a id="ULOG_OUTPUT_LVL"></a>

```c
#define ULOG_OUTPUT_LVL 7
```
