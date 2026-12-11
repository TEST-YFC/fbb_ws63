# HW MbedTLS Config

HW MbedTLS Config 模块提供硬件加固密码层的运行时配置查询与设置接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/hw_mbedtls_config.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [hw_mbedtls_get_config](#hw_mbedtls_get_config) | 查询指定类型的硬件加固密码配置值 |
| [hw_mbedtls_set_config](#hw_mbedtls_set_config) | 设置指定类型的硬件加固密码配置值 |

## Functions

### hw_mbedtls_get_config <a id="hw_mbedtls_get_config"></a>

```c
int hw_mbedtls_get_config(HW_MBEDTLS_CONFIG_TYPES type)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/hw_mbedtls_config.h"
```

**功能说明**

- 查询指定类型的硬件加固密码配置值。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| type | HW_MBEDTLS_CONFIG_TYPES | 配置项类型 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### hw_mbedtls_set_config <a id="hw_mbedtls_set_config"></a>

```c
int hw_mbedtls_set_config(HW_MBEDTLS_CONFIG_TYPES type, int value)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/hw_mbedtls_config.h"
```

**功能说明**

- 设置指定类型的硬件加固密码配置值。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| type | HW_MBEDTLS_CONFIG_TYPES | 配置项类型 | - |
| value | int | 配置值 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
