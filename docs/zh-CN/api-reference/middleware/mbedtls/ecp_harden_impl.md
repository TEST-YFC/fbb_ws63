# ECP Harden Impl

ECP Harden Impl 模块提供椭圆曲线运算硬件加固实现的底层接口，覆盖初始化、密钥生成、共享密钥计算、签名验签与标量乘法。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_alt_ecp_init](#mbedtls_alt_ecp_init) | 初始化椭圆曲线硬件加固运算环境 |
| [mbedtls_alt_ecp_deinit](#mbedtls_alt_ecp_deinit) | 释放椭圆曲线硬件加固运算环境占用的资源 |
| [mbedtls_alt_ecdsa_genkey_impl](#mbedtls_alt_ecdsa_genkey_impl) | 通过硬件加固实现生成 ECC 密钥对 |
| [mbedtls_alt_ecdh_compute_shared_impl](#mbedtls_alt_ecdh_compute_shared_impl) | 通过硬件加固实现计算 ECDH 共享密钥 |
| [mbedtls_alt_ecdsa_sign_impl](#mbedtls_alt_ecdsa_sign_impl) | 通过硬件加固实现生成 ECDSA 签名 |
| [mbedtls_alt_ecdsa_verify_impl](#mbedtls_alt_ecdsa_verify_impl) | 通过硬件加固实现验证 ECDSA 签名 |
| [mbedtls_alt_ecp_mul_impl](#mbedtls_alt_ecp_mul_impl) | 通过硬件加固实现计算椭圆曲线标量乘法 R = k × P |

## Functions

### mbedtls_alt_ecp_init <a id="mbedtls_alt_ecp_init"></a>

```c
int mbedtls_alt_ecp_init(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 初始化椭圆曲线硬件加固运算环境。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecp_deinit <a id="mbedtls_alt_ecp_deinit"></a>

```c
int mbedtls_alt_ecp_deinit(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 释放椭圆曲线硬件加固运算环境占用的资源。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecdsa_genkey_impl <a id="mbedtls_alt_ecdsa_genkey_impl"></a>

```c
int mbedtls_alt_ecdsa_genkey_impl(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *output_priv_key, const mbedtls_alt_ecp_point *output_pub_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现生成 ECC 密钥对。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| output_priv_key | const mbedtls_alt_ecp_data * | 私钥输出数据 | 不为NULL |
| output_pub_key | const mbedtls_alt_ecp_point * | 公钥输出点 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecdh_compute_shared_impl <a id="mbedtls_alt_ecdh_compute_shared_impl"></a>

```c
int mbedtls_alt_ecdh_compute_shared_impl(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_point *input_pub_key, const mbedtls_alt_ecp_data *input_priv_key, const mbedtls_alt_ecp_data *output_shared_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现计算 ECDH 共享密钥。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| input_pub_key | const mbedtls_alt_ecp_point * | 对端公钥点 | 不为NULL |
| input_priv_key | const mbedtls_alt_ecp_data * | 本端私钥数据 | 不为NULL |
| output_shared_key | const mbedtls_alt_ecp_data * | 共享密钥输出数据 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecdsa_sign_impl <a id="mbedtls_alt_ecdsa_sign_impl"></a>

```c
int mbedtls_alt_ecdsa_sign_impl(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *priv_key, const mbedtls_alt_ecp_data *hash_data, const mbedtls_alt_ecp_data *r_data, const mbedtls_alt_ecp_data *s_data)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现生成 ECDSA 签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| priv_key | const mbedtls_alt_ecp_data * | 签名私钥数据 | 不为NULL |
| hash_data | const mbedtls_alt_ecp_data * | 待签名摘要数据 | 不为NULL |
| r_data | const mbedtls_alt_ecp_data * | 签名分量 r 输出数据 | 不为NULL |
| s_data | const mbedtls_alt_ecp_data * | 签名分量 s 输出数据 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecdsa_verify_impl <a id="mbedtls_alt_ecdsa_verify_impl"></a>

```c
int mbedtls_alt_ecdsa_verify_impl(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_point *pub_key, const mbedtls_alt_ecp_data *hash_data, const mbedtls_alt_ecp_data *r_data, const mbedtls_alt_ecp_data *s_data)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现验证 ECDSA 签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| pub_key | const mbedtls_alt_ecp_point * | 验签公钥点 | 不为NULL |
| hash_data | const mbedtls_alt_ecp_data * | 待验签摘要数据 | 不为NULL |
| r_data | const mbedtls_alt_ecp_data * | 签名分量 r | 不为NULL |
| s_data | const mbedtls_alt_ecp_data * | 签名分量 s | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_ecp_mul_impl <a id="mbedtls_alt_ecp_mul_impl"></a>

```c
int mbedtls_alt_ecp_mul_impl(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *k, const mbedtls_alt_ecp_point *p, const mbedtls_alt_ecp_point *r)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecp_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现计算椭圆曲线标量乘法 R = k × P。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| k | const mbedtls_alt_ecp_data * | 标量数据 | 不为NULL |
| p | const mbedtls_alt_ecp_point * | 输入曲线点 | 不为NULL |
| r | const mbedtls_alt_ecp_point * | 结果曲线点输出 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
