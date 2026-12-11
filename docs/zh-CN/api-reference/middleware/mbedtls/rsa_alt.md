# RSA Alt

RSA Alt 模块提供 RSA 算法硬件加固适配的自测接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/rsa_alt.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_rsa_v21_self_test](#mbedtls_rsa_v21_self_test) | 执行 RSA PKCS#1 v2.1 硬件加固实现的自测 |

## Functions

### mbedtls_rsa_v21_self_test <a id="mbedtls_rsa_v21_self_test"></a>

```c
int mbedtls_rsa_v21_self_test(int verbose)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/rsa_alt.h"
```

**功能说明**

- 执行 RSA PKCS#1 v2.1 硬件加固实现的自测。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| verbose | int | 是否输出自测过程信息 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
