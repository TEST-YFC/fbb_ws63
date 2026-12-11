# ECC Genkey Harden

ECC Genkey Harden 模块提供椭圆曲线密钥生成的硬件加固实现接口，基于硬件密码单元生成 ECC 私钥与公钥对。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_genkey_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ecc_genkey_harden](#ecc_genkey_harden) | 基于曲线群基点 G 生成 ECC 密钥对：私钥 d 与公钥 Q |

## Functions

### ecc_genkey_harden <a id="ecc_genkey_harden"></a>

```c
int ecc_genkey_harden(mbedtls_ecp_group *grp, const mbedtls_ecp_point *G, mbedtls_mpi *d, mbedtls_ecp_point *Q, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_genkey_harden.h"
```

**功能说明**

- 基于曲线群基点 G 生成 ECC 密钥对：私钥 d 与公钥 Q。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| G | const mbedtls_ecp_point * | 曲线群基点 | 不为NULL |
| d | mbedtls_mpi * | 生成的私钥出参指针 | 不为NULL |
| Q | mbedtls_ecp_point * | 生成的公钥出参指针 | 不为NULL |
| f_rng | int (\*)(void *, unsigned char *, size_t) | 随机数生成回调 | 不为NULL |
| p_rng | void * | 随机数回调上下文 | 可为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| d | mbedtls_mpi * | 生成的私钥 |
| Q | mbedtls_ecp_point * | 生成的公钥 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
