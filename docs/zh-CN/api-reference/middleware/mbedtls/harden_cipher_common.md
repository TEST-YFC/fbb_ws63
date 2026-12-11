# Harden Cipher Common

Harden Cipher Common 模块提供硬件加固对称密码的公共配置接口，覆盖对称运算控制参数设置与 GCM/CCM 模式配置。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_common.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_cipher_set_ctrl](#mbedtls_cipher_set_ctrl) | 设置对称运算的控制参数：算法、工作模式、密钥长度、位宽与初始向量 |
| [mbedtls_cipher_set_gcm_ccm_config](#mbedtls_cipher_set_gcm_ccm_config) | 设置 GCM/CCM 模式的附加认证数据与标签配置 |

## Functions

### mbedtls_cipher_set_ctrl <a id="mbedtls_cipher_set_ctrl"></a>

```c
int mbedtls_cipher_set_ctrl(crypto_symc_ctrl_t *symc_ctrl, const crypto_symc_alg symc_alg, const crypto_symc_work_mode work_mode, const unsigned int key_len, const crypto_symc_bit_width bit_width, const crypto_symc_iv_change_type iv_change_flag, const unsigned char *iv, const unsigned int iv_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_common.h"
```

**功能说明**

- 设置对称运算的控制参数：算法、工作模式、密钥长度、位宽与初始向量。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| symc_ctrl | crypto_symc_ctrl_t * | 对称运算控制结构体 | 不为NULL |
| symc_alg | const crypto_symc_alg | 对称算法 | - |
| work_mode | const crypto_symc_work_mode | 工作模式 | - |
| key_len | const unsigned int | 密钥长度，单位：Bytes | - |
| bit_width | const crypto_symc_bit_width | 数据位宽 | - |
| iv_change_flag | const crypto_symc_iv_change_type | 初始向量变化类型 | - |
| iv | const unsigned char * | 初始向量 | 可为NULL |
| iv_len | const unsigned int | 初始向量长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_cipher_set_gcm_ccm_config <a id="mbedtls_cipher_set_gcm_ccm_config"></a>

```c
int mbedtls_cipher_set_gcm_ccm_config(crypto_symc_config_aes_ccm_gcm *gcm_config, const unsigned char *aad, const unsigned int aad_len, const unsigned int data_len, const unsigned int tag_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_common.h"
```

**功能说明**

- 设置 GCM/CCM 模式的附加认证数据与标签配置。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| gcm_config | crypto_symc_config_aes_ccm_gcm * | GCM/CCM 配置结构体 | 不为NULL |
| aad | const unsigned char * | 附加认证数据 | 可为NULL |
| aad_len | const unsigned int | 附加认证数据长度，单位：Bytes | - |
| data_len | const unsigned int | 数据长度，单位：Bytes | - |
| tag_len | const unsigned int | 认证标签长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
