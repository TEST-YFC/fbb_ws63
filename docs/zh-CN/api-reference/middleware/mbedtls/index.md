---
html_theme.sidebar_secondary.remove: true
---

# MbedTLS 加固适配

MbedTLS 加固适配提供 mbedtls 密码库在 WS63 硬件密码单元上的加固实现 API，覆盖 AES、哈希、ECC、RSA、大数运算、CMAC、CCM/GCM 与 PBKDF2 等算法的硬件加速接口。

- [AES Alt](aes_alt.md) — AES 硬件上下文结构
- [AES Harden Impl](aes_harden_impl.md) — AES 硬件运算底层接口
- [Bignum Harden](bignum_harden.md) — 大数模幂与模运算硬件接口
- [Blowfish](blowfish.md) — Blowfish 分组密码接口
- [CCM Harden](ccm_harden.md) — CCM 模式硬件接口
- [CMAC Harden](cmac_harden.md) — CMAC 运算硬件接口
- [Crypto Cipher Common Struct](crypto_cipher_common_struct.md) — 密码公共长度常量
- [DFX](dfx.md) — 密码层调试输出接口
- [ECC Genkey Harden](ecc_genkey_harden.md) — ECC 密钥生成硬件接口
- [ECC Harden Common](ecc_harden_common.md) — ECC 公共辅助接口
- [ECDH Harden](ecdh_harden.md) — ECDH 共享密钥硬件接口
- [ECDSA Harden](ecdsa_harden.md) — ECDSA 签名验签硬件接口
- [ECP](ecp.md) — 椭圆曲线点运算接口
- [ECP Harden Impl](ecp_harden_impl.md) — 椭圆曲线硬件运算底层接口
- [GCM Harden](gcm_harden.md) — GCM 模式硬件接口
- [Harden Crypto Cipher Common Struct](harden_crypto_cipher_common_struct.md) — 硬件加固对称密码公共长度常量
- [Hash Harden Common](hash_harden_common.md) — 哈希公共转换接口
- [Hash Harden Impl](hash_harden_impl.md) — 哈希硬件运算底层接口
- [Harden Cipher Adapt](harden_cipher_adapt.md) — 对称密码适配注册接口
- [Harden Cipher Common](harden_cipher_common.md) — 对称密码公共配置接口
- [HW MbedTLS Config](hw_mbedtls_config.md) — 硬件加固运行时配置接口
- [MbedTLS Config](mbedtls_config.md) — mbedtls 编译配置宏
- [MbedTLS Crypto Type](mbedtls_crypto_type.md) — 基础数据类型别名
- [MbedTLS Harden Adapt API](mbedtls_harden_adapt_api.md) — 硬件加固统一适配入口
- [MbedTLS Harden Struct](mbedtls_harden_struct.md) — 公共结构体与算法类型
- [MbedTLS LWIP Adapt](mbedtls_lwip_adapt.md) — LWIP 套接字适配宏
- [MbedTLS Platform Hardware Config](mbedtls_platform_hardware_config.md) — 平台硬件配置宏
- [MD2](md2.md) — MD2 摘要算法接口
- [MD4](md4.md) — MD4 摘要算法接口
- [PBKDF2 HMAC Harden](pbkdf2_hmac_harden.md) — PBKDF2 密钥派生硬件接口
- [RSA Alt](rsa_alt.md) — RSA 自测接口
- [SHA1 Alt](sha1_alt.md) — SHA1 硬件上下文结构
- [SHA256 Alt](sha256_alt.md) — SHA256/SHA224 硬件上下文结构
- [SHA512 Alt](sha512_alt.md) — SHA512/SHA384 硬件上下文结构

```{toctree}
:hidden:
:titlesonly:
:maxdepth: 1

AES Alt <aes_alt>
AES Harden Impl <aes_harden_impl>
Bignum Harden <bignum_harden>
Blowfish <blowfish>
CCM Harden <ccm_harden>
CMAC Harden <cmac_harden>
Crypto Cipher Common Struct <crypto_cipher_common_struct>
DFX <dfx>
ECC Genkey Harden <ecc_genkey_harden>
ECC Harden Common <ecc_harden_common>
ECDH Harden <ecdh_harden>
ECDSA Harden <ecdsa_harden>
ECP <ecp>
ECP Harden Impl <ecp_harden_impl>
GCM Harden <gcm_harden>
Harden Crypto Cipher Common Struct <harden_crypto_cipher_common_struct>
Hash Harden Common <hash_harden_common>
Hash Harden Impl <hash_harden_impl>
Harden Cipher Adapt <harden_cipher_adapt>
Harden Cipher Common <harden_cipher_common>
HW MbedTLS Config <hw_mbedtls_config>
MbedTLS Config <mbedtls_config>
MbedTLS Crypto Type <mbedtls_crypto_type>
MbedTLS Harden Adapt API <mbedtls_harden_adapt_api>
MbedTLS Harden Struct <mbedtls_harden_struct>
MbedTLS LWIP Adapt <mbedtls_lwip_adapt>
MbedTLS Platform Hardware Config <mbedtls_platform_hardware_config>
MD2 <md2>
MD4 <md4>
PBKDF2 HMAC Harden <pbkdf2_hmac_harden>
RSA Alt <rsa_alt>
SHA1 Alt <sha1_alt>
SHA256 Alt <sha256_alt>
SHA512 Alt <sha512_alt>
```
