# ECDSA Harden

ECDSA Harden 模块提供 ECDSA（Elliptic Curve Digital Signature Algorithm）签名与验签的硬件加固实现接口，覆盖签名与验签的可执行性检查及硬件运算。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdsa_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [check_ecdsa_sign_harden_can_do](#check_ecdsa_sign_harden_can_do) | 检查指定曲线与签名长度是否可由硬件加固实现执行签名 |
| [check_ecdsa_verify_harden_can_do](#check_ecdsa_verify_harden_can_do) | 检查指定曲线与数据长度是否可由硬件加固实现执行验签 |
| [ecdsa_sign_harden](#ecdsa_sign_harden) | 通过硬件加固实现生成 ECDSA 签名 r 与 s |
| [ecdsa_verify_harden](#ecdsa_verify_harden) | 通过硬件加固实现验证 ECDSA 签名 r 与 s |

## Functions

### check_ecdsa_sign_harden_can_do <a id="check_ecdsa_sign_harden_can_do"></a>

```c
int check_ecdsa_sign_harden_can_do(mbedtls_ecp_group *grp, int (*f_rng)(void *, unsigned char *, size_t), size_t blen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdsa_harden.h"
```

**功能说明**

- 检查指定曲线与签名长度是否可由硬件加固实现执行签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| f_rng | int (\*)(void *, unsigned char *, size_t) | 随机数生成回调 | 不为NULL |
| blen | size_t | 待签名数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### check_ecdsa_verify_harden_can_do <a id="check_ecdsa_verify_harden_can_do"></a>

```c
int check_ecdsa_verify_harden_can_do(mbedtls_ecp_group *grp, const unsigned char *buf, size_t blen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdsa_harden.h"
```

**功能说明**

- 检查指定曲线与数据长度是否可由硬件加固实现执行验签。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| buf | const unsigned char * | 待验签数据 | 不为NULL |
| blen | size_t | 待验签数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecdsa_sign_harden <a id="ecdsa_sign_harden"></a>

```c
int ecdsa_sign_harden(mbedtls_ecp_group *grp, mbedtls_mpi *r, mbedtls_mpi *s, const mbedtls_mpi *d, const unsigned char *buf, size_t blen, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdsa_harden.h"
```

**功能说明**

- 通过硬件加固实现生成 ECDSA 签名 r 与 s。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| r | mbedtls_mpi * | 签名分量 r 出参指针 | 不为NULL |
| s | mbedtls_mpi * | 签名分量 s 出参指针 | 不为NULL |
| d | const mbedtls_mpi * | 签名私钥 | 不为NULL |
| buf | const unsigned char * | 待签名数据 | 不为NULL |
| blen | size_t | 待签名数据长度，单位：Bytes | - |
| f_rng | int (\*)(void *, unsigned char *, size_t) | 随机数生成回调 | 不为NULL |
| p_rng | void * | 随机数回调上下文 | 可为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| r | mbedtls_mpi * | 签名分量 r |
| s | mbedtls_mpi * | 签名分量 s |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecdsa_verify_harden <a id="ecdsa_verify_harden"></a>

```c
int ecdsa_verify_harden(mbedtls_ecp_group *grp, const unsigned char *buf, size_t blen, const mbedtls_ecp_point *Q, const mbedtls_mpi *r, const mbedtls_mpi *s)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdsa_harden.h"
```

**功能说明**

- 通过硬件加固实现验证 ECDSA 签名 r 与 s。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| buf | const unsigned char * | 待验签数据 | 不为NULL |
| blen | size_t | 待验签数据长度，单位：Bytes | - |
| Q | const mbedtls_ecp_point * | 验签公钥点 | 不为NULL |
| r | const mbedtls_mpi * | 签名分量 r | 不为NULL |
| s | const mbedtls_mpi * | 签名分量 s | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
