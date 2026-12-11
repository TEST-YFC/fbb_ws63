# USB OS Adapt

USB OS Adapt 模块定义 USB 驱动在 LiteOS 系统上的适配宏，覆盖 DMA 缓存操作、地址映射、互斥锁初始值、队列无效值、任务参数与设备挂载标志。

**模块公共头文件**

```c
#include "kernel/liteos/liteos_v208.5.0/Huawei_LiteOS/drivers/usb/adapt_liteos/usb_os_adapt.h"
```

## Macros

### USB_DMA_CACHE_INV <a id="USB_DMA_CACHE_INV"></a>

```c
#define USB_DMA_CACHE_INV	dma_cache_inv
```

### USB_DMA_CACHE_CLR <a id="USB_DMA_CACHE_CLR"></a>

```c
#define USB_DMA_CACHE_CLR	dma_cache_clean
```

### USB_DMA_PA_TO_VA <a id="USB_DMA_PA_TO_VA"></a>

```c
#define USB_DMA_PA_TO_VA(daddr)	(daddr)
```

### USB_DMA_VA_TO_PA <a id="USB_DMA_VA_TO_PA"></a>

```c
#define USB_DMA_VA_TO_PA(vaddr)	(vaddr)
```

### IO_DEVICE_ADDR <a id="IO_DEVICE_ADDR"></a>

```c
#define IO_DEVICE_ADDR(addr)	(addr)
```

### USB_MUTEX_INIT_VAL <a id="USB_MUTEX_INIT_VAL"></a>

```c
#define USB_MUTEX_INIT_VAL	{ MTX_NOT_INIT }
```

### INVALID_MUX <a id="INVALID_MUX"></a>

```c
#define INVALID_MUX 0xFFFFFFFF
```

### USB_QUEUE_INVALID <a id="USB_QUEUE_INVALID"></a>

```c
#define USB_QUEUE_INVALID	KERNEL_QUEUE_LIMIT
```

### USB_TASK_PARAM_INIT_ARG <a id="USB_TASK_PARAM_INIT_ARG"></a>

```c
#define USB_TASK_PARAM_INIT_ARG	LOS_TASK_PARAM_INIT_ARG
```

### BUS_PROBE_GENERIC <a id="BUS_PROBE_GENERIC"></a>

```c
#define	BUS_PROBE_GENERIC	0
```

### IS_USB_DEVICE_ATTACHING <a id="IS_USB_DEVICE_ATTACHING"></a>

```c
#define IS_USB_DEVICE_ATTACHING(dev)	((dev)->dev_attaching)
```

### USBD_SET_ATTACHING <a id="USBD_SET_ATTACHING"></a>

```c
#define USBD_SET_ATTACHING(dev)		((dev)->dev_attaching = 1)
```

### USB3_HEADER_PATH <a id="USB3_HEADER_PATH"></a>

```c
#define USB3_HEADER_PATH	"soc/usb3.h"
```

### USB_HEADER_PATH <a id="USB_HEADER_PATH"></a>

```c
#define USB_HEADER_PATH		"soc/usb.h"
```

### UART_HEADER_PATH <a id="UART_HEADER_PATH"></a>

```c
#define UART_HEADER_PATH	"soc/uart.h"
```
