# Bignum Harden

Bignum Harden 模块提供大数运算的硬件加固实现接口，覆盖模幂与模运算的可执行性检查及硬件计算。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/bignum_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [check_exp_mod_harden_can_do](#check_exp_mod_harden_can_do) | 检查模幂运算是否可由硬件加固实现执行 |
| [check_mod_harden_can_do](#check_mod_harden_can_do) | 检查模运算是否可由硬件加固实现执行 |
| [exp_mod_harden](#exp_mod_harden) | 通过硬件加固实现计算模幂结果 X = A^E mod N |
| [mod_harden](#mod_harden) | 通过硬件加固实现计算模运算结果 R = A mod B |

## Functions

### check_exp_mod_harden_can_do <a id="check_exp_mod_harden_can_do"></a>

```c
int check_exp_mod_harden_can_do(const mbedtls_mpi *A, const mbedtls_mpi *E, const mbedtls_mpi *N)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/bignum_harden.h"
```

**功能说明**

- 检查模幂运算是否可由硬件加固实现执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| A | const mbedtls_mpi * | 底数大数 | 不为NULL |
| E | const mbedtls_mpi * | 指数大数 | 不为NULL |
| N | const mbedtls_mpi * | 模数大数 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### check_mod_harden_can_do <a id="check_mod_harden_can_do"></a>

```c
int check_mod_harden_can_do(const mbedtls_mpi *A, const mbedtls_mpi *B)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/bignum_harden.h"
```

**功能说明**

- 检查模运算是否可由硬件加固实现执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| A | const mbedtls_mpi * | 被除数大数 | 不为NULL |
| B | const mbedtls_mpi * | 除数大数 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### exp_mod_harden <a id="exp_mod_harden"></a>

```c
int exp_mod_harden(mbedtls_mpi *X, const mbedtls_mpi *A, const mbedtls_mpi *E, const mbedtls_mpi *N)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/bignum_harden.h"
```

**功能说明**

- 通过硬件加固实现计算模幂结果 X = A^E mod N。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| X | mbedtls_mpi * | 模幂结果出参指针 | 不为NULL |
| A | const mbedtls_mpi * | 底数大数 | 不为NULL |
| E | const mbedtls_mpi * | 指数大数 | 不为NULL |
| N | const mbedtls_mpi * | 模数大数 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| X | mbedtls_mpi * | 模幂运算结果 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mod_harden <a id="mod_harden"></a>

```c
int mod_harden(mbedtls_mpi *R, const mbedtls_mpi *A, const mbedtls_mpi *B)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/bignum_harden.h"
```

**功能说明**

- 通过硬件加固实现计算模运算结果 R = A mod B。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| R | mbedtls_mpi * | 模运算结果出参指针 | 不为NULL |
| A | const mbedtls_mpi * | 被除数大数 | 不为NULL |
| B | const mbedtls_mpi * | 除数大数 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| R | mbedtls_mpi * | 模运算结果 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
