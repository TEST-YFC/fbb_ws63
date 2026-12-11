# SLE Mesh System

SLE Mesh System 模块提供 SLE Mesh 协议栈的初始化接口，并定义节点能力、地址类型、路由能力、算法类型与连接方式等全网公共配置项。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_system.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_init](#sle_mesh_init) | 星闪mesh初始化 |

## Functions

### sle_mesh_init <a id="sle_mesh_init"></a>

```c
errcode_t sle_mesh_init(sle_mesh_init_param_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_system.h"
```

**功能说明**

- 星闪mesh协议栈初始化。

**前置条件**

- 需在启动 mesh 网络前调用。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | [sle_mesh_init_param_t](#struct_sle_mesh_init_param_t) * | 初始化参数信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_route_capability_t <a id="enum_sle_mesh_route_capability_t"></a>

```c
typedef enum {
    SLE_MESH_ROUTE_CAP_AODV = 1,
    SLE_MESH_ROUTE_CAP_RPL = 2,
    SLE_MESH_ROUTE_CAP_RIP = 4,
    SLE_MESH_ROUTE_CAP_PRIVATE_RIP = 8,
} sle_mesh_route_capability_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ROUTE_CAP_AODV | 1 | AODV路由能力 |
| SLE_MESH_ROUTE_CAP_RPL | 2 | RPL路由能力 |
| SLE_MESH_ROUTE_CAP_RIP | 4 | RIP路由能力 |
| SLE_MESH_ROUTE_CAP_PRIVATE_RIP | 8 | 私有RIP路由能力 |

### sle_mesh_network_addr_type_t <a id="enum_sle_mesh_network_addr_type_t"></a>

```c
typedef enum {
    SLE_MESH_ADDR_TYPE_UNPROXY = 0,
    SLE_MESH_ADDR_TYPE_PROXY = 1,
} sle_mesh_network_addr_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ADDR_TYPE_UNPROXY | 0 | 非代理地址 |
| SLE_MESH_ADDR_TYPE_PROXY | 1 | 代理地址 |

### sle_mesh_node_capability_t <a id="enum_sle_mesh_node_capability_t"></a>

```c
typedef enum {
    SLE_MESH_NODE_CAP_ADDR_ASSIGN = 1,
    SLE_MESH_NODE_CAP_ADDR_ASSIGN_AGENT = 2,
    SLE_MESH_NODE_CAP_MESSAGE_CACHE = 4,
    SLE_MESH_NODE_CAP_MESSAGE_FORWARDER = 8,
    SLE_MESH_NODE_CAP_ROLE_TRANSITION = 16,
} sle_mesh_node_capability_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NODE_CAP_ADDR_ASSIGN | 1 | 地址分配能力 |
| SLE_MESH_NODE_CAP_ADDR_ASSIGN_AGENT | 2 | 地址分配代理能力 |
| SLE_MESH_NODE_CAP_MESSAGE_CACHE | 4 | 网络报文缓存能力 |
| SLE_MESH_NODE_CAP_MESSAGE_FORWARDER | 8 | 网络报文转发能力 |
| SLE_MESH_NODE_CAP_ROLE_TRANSITION | 16 | 网络角色转换（升降级）能力 |

### sle_mesh_connect_capability_t <a id="enum_sle_mesh_connect_capability_t"></a>

```c
typedef enum {
    SLE_MESH_CONNECT_CAPABILITY_LINK = 1,
    SLE_MESH_CONNECT_CAPABILITY_BROADCAST = 2,
} sle_mesh_connect_capability_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_CONNECT_CAPABILITY_LINK | 1 | 节点连接能力：链路 |
| SLE_MESH_CONNECT_CAPABILITY_BROADCAST | 2 | 节点连接能力：广播 |

### sle_mesh_node_addr_assign_policy_t <a id="enum_sle_mesh_node_addr_assign_policy_t"></a>

```c
typedef enum {
    SLE_MESH_NODE_DYNAMIC_ADDR_ALLOC = 0x1,
    SLE_MESH_NODE_STATIC_ADDR_ALLOC = 0x2,
    SLE_MESH_NODE_SIMPLE_TREE_ADDR_ALLOC = 0x4,
    SLE_MESH_NODE_ADDR_ACCIGN_POLICY_BUTT,
} sle_mesh_node_addr_assign_policy_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NODE_DYNAMIC_ADDR_ALLOC | 0x1 | 节点地址动态分配策略 |
| SLE_MESH_NODE_STATIC_ADDR_ALLOC | 0x2 | 节点地址静态分配策略 |
| SLE_MESH_NODE_SIMPLE_TREE_ADDR_ALLOC | 0x4 | 节点地址简单树分配策略 |
| SLE_MESH_NODE_ADDR_ACCIGN_POLICY_BUTT | 0x8 | 分配策略边界值 |

### sle_mesh_con_mode_t <a id="enum_sle_mesh_con_mode_t"></a>

```c
typedef enum {
    SLE_MESH_ASYNCHRONOUS_LINK_MODE = 0x1,
    SLE_MESH_SYNCHRONOUS_BROADCAST_MODE = 0x2,
    SLE_MESH_CON_MODE_BUTT,
} sle_mesh_con_mode_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ASYNCHRONOUS_LINK_MODE | 0x1 | 邻居节点使用异步链路通信 |
| SLE_MESH_SYNCHRONOUS_BROADCAST_MODE | 0x2 | 邻居节点使用同步广播通信 |
| SLE_MESH_CON_MODE_BUTT | 0x3 | 连接方式边界值 |

## Structures

### sle_mesh_init_param_t <a id="struct_sle_mesh_init_param_t"></a>

```c
typedef struct {
    uint8_t node_cap;
    uint8_t addr_type;
    uint16_t route_cap;
    uint8_t auth_algo;
    uint8_t complete_algo;
    uint8_t key_nego_algo;
    uint8_t key_derivate_algo;
    uint8_t node_con_mode;
    uint8_t node_appearance[SLE_MESH_DEVICE_APPEARANCE_LEN];
} sle_mesh_init_param_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| node_cap | uint8_t | 节点能力位图，参考 sle_mesh_node_capability_t |
| addr_type | uint8_t | 地址类型，参考 sle_mesh_network_addr_type_t |
| route_cap | uint16_t | 网络节点路由能力，参考 sle_mesh_route_capability_t |
| auth_algo | uint8_t | 认证加密算法，参考 sle_mesh_auth_algo_t |
| complete_algo | uint8_t | 完整性保护算法，参考 sle_mesh_complete_algo_t |
| key_nego_algo | uint8_t | 密钥协商算法类型，参考 sle_mesh_key_nego_algo_t |
| key_derivate_algo | uint8_t | 密钥派生算法类型，参考 sle_mesh_key_derivation_algo_t |
| node_con_mode | uint8_t | 网络内节点连接方式，参考 sle_mesh_con_mode_t |
| node_appearance | uint8_t[SLE_MESH_DEVICE_APPEARANCE_LEN] | 网络设备外观 |
