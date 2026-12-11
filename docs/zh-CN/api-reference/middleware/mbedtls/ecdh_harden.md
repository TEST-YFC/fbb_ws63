# ECDH Harden

ECDH Harden 模块提供椭圆曲线 DH（Diffie-Hellman）密钥协商的硬件加固实现接口，基于公私钥在硬件密码单元上计算共享密钥，供 mbedtls ECDH 算法适配层调用。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdh_harden.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ecdh_harden](#ecdh_harden) | 计算ECDH共享密钥 |

## Functions

### ecdh_harden <a id="ecdh_harden"></a>

```c
int ecdh_harden(mbedtls_ecp_group *grp, mbedtls_mpi *z,
                const mbedtls_ecp_point *Q, const mbedtls_mpi *d,
                int (*f_rng)(void *, unsigned char *, size_t),
                void *p_rng)
```

**声明头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecdh_harden.h"
```

**功能说明**

- 基于对端的公钥 Q 与本端私钥 d，在硬件密码单元上计算 ECDH（Elliptic Curve Diffie-Hellman）共享密钥并写入 z。
- 支持 Curve25519 小端读取与 SECP521R1 前导 2 字节对齐裁剪的特殊处理。

**前置条件**

- 曲线组 grp 已按所选椭圆曲线完成初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| Q | const mbedtls_ecp_point * | 对端公钥点 | 不为NULL |
| d | const mbedtls_mpi * | 本端私钥 | 不为NULL |
| f_rng | int (\*)(void *, unsigned char *, size_t) | 随机数生成回调，当前硬件实现未使用 | 可为NULL |
| p_rng | void * | 传递给随机数回调的上下文，当前硬件实现未使用 | 可为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| z | mbedtls_mpi * | 计算得到的共享密钥，由函数填充 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 共享密钥计算成功 | 公私钥创建与共享密钥生成均成功 |
| MBEDTLS_ERR_ECP_ALLOC_FAILED | 内存申请失败 | 共享密钥缓冲区分配失败 |
| MBEDTLS_ERR_PLATFORM_HW_ACCEL_FAILED | 硬件加速执行失败 | 硬件密码单元初始化或密钥协商执行失败 |
| Other | 其他错误码 | 公钥或私钥创建失败时返回对应错误 |
