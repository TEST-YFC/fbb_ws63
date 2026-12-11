# DFX

DFX 模块提供硬件加固密码层的调试输出接口，覆盖曲线组、十六进制数据、大数与曲线点的信息打印。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/dfx.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_dump_grp_id](#mbedtls_dump_grp_id) | 打印椭圆曲线群 ID 的调试信息 |
| [mbedtls_dump_hex](#mbedtls_dump_hex) | 按名称打印十六进制数据缓冲区的调试信息 |
| [mbedtls_dump_mpi](#mbedtls_dump_mpi) | 按名称打印大数变量的调试信息 |
| [mbedtls_dump_point](#mbedtls_dump_point) | 按名称打印曲线点的调试信息 |

## Functions

### mbedtls_dump_grp_id <a id="mbedtls_dump_grp_id"></a>

```c
void mbedtls_dump_grp_id(mbedtls_ecp_group_id group_id)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/dfx.h"
```

**功能说明**

- 打印椭圆曲线群 ID 的调试信息。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | mbedtls_ecp_group_id | 椭圆曲线群 ID | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_dump_hex <a id="mbedtls_dump_hex"></a>

```c
void mbedtls_dump_hex(const char* name, const unsigned char* buf, unsigned int buf_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/dfx.h"
```

**功能说明**

- 按名称打印十六进制数据缓冲区的调试信息。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| name | const char* | 数据名称 | 可为NULL |
| buf | const unsigned char* | 数据缓冲区 | 可为NULL |
| buf_len | unsigned int | 数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_dump_mpi <a id="mbedtls_dump_mpi"></a>

```c
void mbedtls_dump_mpi(const char* name, const mbedtls_mpi *mpi)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/dfx.h"
```

**功能说明**

- 按名称打印大数变量的调试信息。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| name | const char* | 大数名称 | 可为NULL |
| mpi | const mbedtls_mpi * | 大数变量 | 可为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_dump_point <a id="mbedtls_dump_point"></a>

```c
void mbedtls_dump_point(const char* name, const mbedtls_ecp_point *point)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/dfx.h"
```

**功能说明**

- 按名称打印曲线点的调试信息。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| name | const char* | 曲线点名称 | 可为NULL |
| point | const mbedtls_ecp_point * | 曲线点变量 | 可为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
