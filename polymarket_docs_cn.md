# Polymarket 开发者文档

> 在全球最大的预测市场上构建应用。使用 Polymarket API 进行交易、集成和访问实时市场数据。

---

## 目录

1. [快速入门](#快速入门)
2. [核心概念](#核心概念)
   - [市场与事件](#市场与事件)
   - [持仓与代币](#持仓与代币)
   - [价格与订单簿](#价格与订单簿)
   - [订单生命周期](#订单生命周期)
   - [市场结算](#市场结算)
   - [pUSD 介绍](#pusd-介绍)
3. [认证](#认证)
4. [交易](#交易)
   - [概述](#交易概述)
   - [创建订单](#创建订单)
   - [取消订单](#取消订单)
   - [费用结构](#费用结构)
5. [Builder 程序](#builder-程序)
   - [概述](#builder-概述)
   - [Builder 代码](#builder-代码)
   - [Builder 费用](#builder-费用)
6. [做市商指南](#做市商指南)
   - [概述](#做市商概述)
   - [做市商返佣](#做市商返佣)
7. [TypeScript SDK](#typescript-sdk)
8. [API 端点](#api-端点)

---

## 快速入门

在几分钟内完成您的第一个 API 请求 —— 获取市场数据并下单。

### 步骤 1：获取市场

所有数据端点都是公开的 —— 无需 API 密钥或认证。使用 markets 端点查找市场并获取其代币 ID：

```bash
curl "https://gamma-api.polymarket.com/markets?active=true&closed=false&limit=1"
```

TypeScript 示例：
```typescript
const response = await fetch(
  "https://gamma-api.polymarket.com/markets?active=true&closed=false&limit=1"
);
const markets = await response.json();

const market = markets[0];
console.log(market.question);
console.log(market.clobTokenIds);
// ["123456...", "789012..."]  — [Yes 代币 ID, No 代币 ID]
```

Python 示例：
```python
import requests

response = requests.get(
    "https://gamma-api.polymarket.com/markets",
    params={"active": "true", "closed": "false", "limit": 1}
)
markets = response.json()

market = markets[0]
print(market["question"])
print(market["clobTokenIds"])
```

### 步骤 2：安装 SDK

```bash
# TypeScript
npm install @polymarket/clob-client-v2 viem

# Python
pip install py-clob-client-v2

# Rust
cargo add polymarket_client_sdk_v2 --features gamma,clob
```

### 步骤 3：设置客户端

派生 API 凭证并初始化交易客户端：

```typescript
import { ClobClient } from "@polymarket/clob-client-v2";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const HOST = "https://clob.polymarket.com";
const CHAIN_ID = 137; // Polygon 主网
const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const signer = createWalletClient({ account, transport: http() });

// 派生 API 凭证 (L1 → L2 认证)
const tempClient = new ClobClient({ host: HOST, chain: CHAIN_ID, signer });
const apiCreds = await tempClient.createOrDeriveApiKey();

// 初始化交易客户端
const client = new ClobClient({
  host: HOST,
  chain: CHAIN_ID,
  signer,
  creds: apiCreds,
  signatureType: 0, // 签名类型: 0 = EOA
  funderAddress: account.address,
});
```

### 步骤 4：下单

使用步骤 1 中的 `token_id` 下限价单：

```typescript
import { Side, OrderType } from "@polymarket/clob-client-v2";

// 获取市场详情以获取 tick size 和 neg risk
const market = await client.getMarket("YOUR_CONDITION_ID");
const tickSize = String(market.minimum_tick_size);
const negRisk = market.neg_risk;

const response = await client.createAndPostOrder(
  {
    tokenID: "YOUR_TOKEN_ID",
    price: 0.50,
    size: 10,
    side: Side.BUY,
  },
  {
    tickSize,
    negRisk,
  },
);

console.log("Order ID:", response.orderID);
console.log("Status:", response.status);
```

---

## 核心概念

### 市场与事件

Polymarket 上的每个预测都围绕两个核心概念构建：**市场** 和 **事件**。

#### 市场

**市场** 是 Polymarket 上可交易的基本单位。每个市场代表一个具有是/否结果的二元问题。

每个市场都有：
- **Condition ID**：市场条件在 CTF 合约中的唯一标识符
- **Question ID**：用于结算的市场问题哈希值
- **Token IDs**：用于在 CLOB 上交易的 ERC1155 代币 ID — 一个代表"是"，一个代表"否"

> 注意：只有当 `enableOrderBook` 为 `true` 时，市场才能通过 CLOB 进行交易。

#### 事件

**事件** 是将一个或多个相关市场组合在一起的容器。事件提供组织结构，并支持多结果预测。

**单市场事件**：
```
事件：比特币会在2024年12月达到10万美元吗？
└── 市场：比特币会在2024年12月达到10万美元吗？(是/否)
```

**多市场事件**：
```
事件：谁将赢得2024年总统大选？
├── 市场：唐纳德·特朗普？(是/否)
├── 市场：乔·拜登？(是/否)
├── 市场：卡玛拉·哈里斯？(是/否)
└── 市场：其他人？(是/否)
```

#### 市场标识

每个市场和事件都有一个唯一的 **slug**，出现在 Polymarket URL 中：

```
https://polymarket.com/event/fed-decision-in-october
                              └── slug: fed-decision-in-october
```

---

### 持仓与代币

Polymarket 上的每个预测都由 **结果代币** 表示。当您交易时，您正在买卖这些代币。您的 **持仓** 就是您在某个市场中的代币余额。

#### 结果代币

每个市场正好有两个结果代币：

| 代币 | 赎回价值 | 条件 |
| --- | --- | --- |
| **是** | $1.00 | 事件发生 |
| **否** | $1.00 | 事件未发生 |

代币是 Polygon 上的 **ERC1155** 资产，使用 Gnosis 条件代币框架 (CTF)。这意味着它们完全在链上，并作为标准 ERC1155 代币运行。

> 结果代币始终完全抵押。存在的每个是/否代币对都由锁定在 CTF 合约中的 $1 pUSD 抵押品支持。

#### 代币操作

**拆分 (Split)**：将 pUSD 转换为结果代币。拆分 $1 会创建 1 个"是"代币和 1 个"否"代币。

```
$100 pUSD → 100 个"是"代币 + 100 个"否"代币
```

**交易 (Trade)**：在订单簿上买卖代币。

- 以 $0.60 买入"是" → 支付 $0.60，获得 1 个"是"代币
- 以 $0.60 卖出"是" → 放弃 1 个"是"代币，获得 $0.60

**合并 (Merge)**：将完整的一组代币转换回 pUSD。合并需要等量的"是"和"否"代币。

```
100 个"是"代币 + 100 个"否"代币 → $100 pUSD
```

**赎回 (Redeem)**：市场结算后，将获胜代币兑换为 pUSD。

| 结果 | "是"代币 | "否"代币 |
| --- | --- | --- |
| 事件发生 | 价值 $1 每个 | 价值 $0 |
| 事件未发生 | 价值 $0 | 价值 $1 每个 |

---

### 价格与订单簿

Polymarket 使用 **中央限价订单簿 (CLOB)** 进行交易。价格不是由 Polymarket 设定的——它们来自供需关系，因为用户相互交易。

#### 价格即概率

Polymarket 上的每股价格在 $0.00 到 $1.00 之间。价格直接代表市场对该结果概率的判断。

| 价格 | 隐含概率 |
| --- | --- |
| $0.25 | 25% 可能性 |
| $0.50 | 50% 可能性 |
| $0.75 | 75% 可能性 |

> 显示的价格是买卖价差的 **中点**。如果价差大于 $0.10，则显示最后交易价格。

#### 订单簿

订单簿是市场所有开放买卖订单的列表。它有两面：

| 方向 | 描述 |
| --- | --- |
| 买方 | 买入订单——交易者愿意支付的最高价格 |
| 卖方 | 卖出订单——交易者愿意接受的最低价格 |

**价差** 是最高买入价和最低卖出价之间的差距。更窄的价差意味着市场流动性更好。

#### 订单类型

**市价单**：以最佳可用价格立即执行。当您想要即时执行并愿意支付价差时使用。

- **买入**：您支付最低卖出价
- **卖出**：您获得最高买入价

**限价单**：仅在指定价格或更好的价格执行。当您想要价格控制并愿意等待时使用。

- 您的订单停留在订单簿中，直到有人与其交易
- 订单可以 **部分成交**，因为不同的交易者匹配您订单的部分
- 您可以随时取消未成交的订单

#### 交易如何工作

Polymarket 的 CLOB 是 **混合去中心化** 的：

1. **链下撮合** — 运营商匹配兼容的订单
2. **链上结算** — 匹配的交易通过智能合约结算

这种设计为您提供了集中式撮合的速度和链上结算的安全性。您始终保持对资金的控制权。

---

### 订单生命周期

Polymarket 上的每笔交易都遵循特定的生命周期。订单在链下创建，由运营商撮合，并通过智能合约在链上结算。

#### 订单如何工作

Polymarket 上的所有订单都是 **限价单**。限价单指定您愿意支付（或接受）的价格和您想要交易的数量。

订单是 **EIP712 签名消息**。当您下单时，您使用私钥签署结构化消息。此签名授权交易所合约代表您执行交易——而无需托管您的资金。

#### 订单类型

| 类型 | 行为 | 用例 |
| --- | --- | --- |
| **GTC** | 撤销前有效 — 在订单簿上停留直到成交或取消 | 标准限价单 |
| **GTD** | 指定日期前有效 — 在指定时间自动过期 | 时间限制订单 |
| **FOK** | 全部成交或取消 — 立即全部成交或立即取消 | 全部或无执行 |
| **FAK** | 成交并取消 — 成交可用部分，取消其余 | 可接受部分成交 |

#### Post-Only 订单

Post-only 订单保证您始终是做市商。如果订单会立即匹配（穿越价差），它会被拒绝而不是执行。

#### 订单状态

下单时，它会收到以下状态之一：

| 状态 | 描述 |
| --- | --- |
| `live` | 订单在订单簿上停留 |
| `matched` | 订单立即匹配 |
| `delayed` | 市价单受 1 秒撮合延迟限制（体育市场） |
| `unmatched` | 市价单但延迟期满后未能匹配 — 放置仍然成功 |

#### 交易状态

撮合后，交易会经历以下状态：

| 状态 | 终态 | 描述 |
| --- | --- | --- |
| `MATCHED` | 否 | 交易已匹配，发送给执行器进行链上提交 |
| `MINED` | 否 | 交易已上链，尚未确认 |
| `CONFIRMED` | 是 | 交易已达到最终性，成功 |
| `RETRYING` | 否 | 交易失败，正在重试 |
| `FAILED` | 是 | 交易永久失败 |

---

### 市场结算

当事件结果变得已知时，市场被 **结算**。结算确定哪个结果获胜，允许获胜代币持有者以每个 $1 的价格赎回。失败代币变得毫无价值。

Polymarket 使用 **UMA 乐观预言机** 进行去中心化、无许可的结算。任何人都可以提议一个结果，如果认为不正确，任何人都可以争议。

#### 结算规则

每个市场都有预定义的结算规则，规定：
- **结算来源** — 结果将从何处确定（例如官方公告、特定网站）
- **结束日期** — 市场何时有资格结算
- **边缘情况** — 如何处理模糊情况

> 始终在交易前阅读结算规则。市场标题描述了问题，但 **规则** 定义了如何结算。

#### 结算流程

1. **提议**：任何人可以通过以下方式提议结算：
   - 选择获胜结果
   - 发布保证金（通常为 $750 pUSD）
   - 向 UMA 预言机提交提议

2. **争议期**：提议后有 **2 小时争议期**：
   - 如果无争议：提议被接受，市场结算
   - 如有争议：开始新的一轮提议。如果第二轮提议也被争议，则通过 UMA DVM（数据验证机制）进行代币持有者投票。

3. **争议**：要争议一个提议：
   - 发布反保证金（与提议者相同金额，通常为 $750）
   - 争议触发新一轮提议，或者如果在第二轮，进入辩论期

4. **UMA 投票**：辩论期后，UMA 代币持有者对正确结果进行投票。投票过程大约需要 48 小时。

#### 结算后

市场结算后：
- **交易停止** — 您不能再买卖该市场的代币
- **获胜代币** 变为可赎回，每个价值 $1.00
- **失败代币** 变得毫无价值（$0.00）

---

### pUSD 介绍

**pUSD**（Polymarket USD）是 Polymarket 上所有交易使用的抵押代币。它是 Polygon 上的标准 ERC-20 代币，由 USDC 支持。

#### 关键信息

| 属性 | 值 |
| --- | --- |
| 代币标准 | ERC-20 |
| 网络 | Polygon 主网 |
| 精度 | 6 位小数 |
| 支持 | USDC（链上强制） |
| 可转让 | 是 — 标准 ERC-20 |

#### 包装 — USDC.e → pUSD

使用 **CollateralOnramp** 将 USDC.e 包装为 pUSD：

```solidity
function wrap(address _asset, address _to, uint256 _amount) external
```

参数：
- `_asset` — 被包装资产的地址。必须是 USDC.e。
- `_to` — 铸造的 pUSD 的接收者。
- `_amount` — 包装金额，以 USDC.e 基本单位（6 位小数）。

TypeScript 示例：
```typescript
import { createWalletClient, http, parseAbi, parseUnits } from "viem";
import { polygon } from "viem/chains";
import { privateKeyToAccount } from "viem/accounts";

const ONRAMP = "0x93070a847efEf7F70739046A929D47a521F5B8ee" as const;
const USDCE = "0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174" as const;

const amount = parseUnits("100", 6); // 100 USDC.e

// 1. 批准 Onramp 支付您的 USDC.e
const approveHash = await walletClient.writeContract({
  address: USDCE,
  abi: parseAbi(["function approve(address spender, uint256 amount) returns (bool)"]),
  functionName: "approve",
  args: [ONRAMP, amount],
});

// 2. 包装 USDC.e → pUSD
const wrapHash = await walletClient.writeContract({
  address: ONRAMP,
  abi: parseAbi(["function wrap(address _asset, address _to, uint256 _amount)"]),
  functionName: "wrap",
  args: [USDCE, account.address, amount],
});
```

#### 解包 — pUSD → USDC.e

使用 **CollateralOfframp** 将 pUSD 解包回 USDC.e：

```solidity
function unwrap(address _asset, address _to, uint256 _amount) external
```

---

## 认证

CLOB API 使用两级认证：**L1（私钥）** 和 **L2（API 密钥）**。

### 公开 vs 认证

| 类型 | 端点 |
| --- | --- |
| **公开（无认证）** | Gamma API、Data API 和 CLOB 读取端点（订单簿、价格、价差）无需认证 |
| **认证（CLOB）** | CLOB 交易端点（下单、取消、心跳）需要所有 5 个 `POLY_*` L2 HTTP 头 |

### 两级认证模型

#### L1 认证

L1 认证使用钱包私钥签署请求头中使用的 EIP-712 消息。它证明对私钥的所有权和控制权。

**用于：**
- 创建 API 凭证
- 派生现有 API 凭证
- 本地签署和创建用户订单

#### L2 认证

L2 使用从 L1 认证生成的 API 凭证（apiKey、secret、passphrase）。这些仅用于认证向 CLOB API 发出的请求。请求使用 HMAC-SHA256 签名。

**用于：**
- 取消或获取用户的开放订单
- 检查用户的余额和授权
- 发布用户的签名订单

### 获取 API 凭证

使用 SDK：

```typescript
import { ClobClient } from "@polymarket/clob-client-v2";
import { createWalletClient, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const account = privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`);
const signer = createWalletClient({ account, transport: http() });

const client = new ClobClient({
  host: "https://clob.polymarket.com",
  chain: 137,
  signer,
});

// 创建新凭证或派生现有凭证
const credentials = await client.createOrDeriveApiKey();

console.log(credentials);
// {
//   key: "550e8400-e29b-41d4-a716-446655440000",
//   secret: "base64EncodedSecretString",
//   passphrase: "randomPassphraseString"
// }
```

Python 示例：
```python
from py_clob_client_v2 import ClobClient
import os

client = ClobClient(
    host="https://clob.polymarket.com",
    chain_id=137,
    key=os.getenv("PRIVATE_KEY")
)

credentials = client.create_or_derive_api_key()
```

### 签名类型和资金方

初始化 L2 客户端时，必须指定钱包的 **signatureType** 和持有资金的 **funder** 地址：

| 签名类型 | 值 | 描述 |
| --- | --- | --- |
| EOA | `0` | 标准以太坊钱包（MetaMask）。资金方是 EOA 地址，需要 POL 支付 gas |
| POLY_PROXY | `1` | 现有 Polymarket 代理钱包流程 |
| GNOSIS_SAFE | `2` | 现有 Gnosis Safe 钱包流程 |
| POLY_1271 | `3` | 新 API 用户的存款钱包流程。资金方是存款钱包地址 |

> 新 API 用户应使用签名类型 `3` 的存款钱包。

---

## 交易

### 交易概述

Polymarket 的 CLOB（中央限价订单簿）是一个混合去中心化交易系统——链下订单撮合和通过交易所合约的链上结算。所有交易都是非托管的。

#### 认证

CLOB 使用两级认证：

| 级别 | 方法 | 目的 |
| --- | --- | --- |
| **L1** | EIP-712 签名（私钥） | 创建或派生 API 凭证 |
| **L2** | HMAC-SHA256（API 凭证） | 下单、取消订单、查询交易 |

#### 签名类型

| 钱包类型 | ID | 使用场景 | 资金方地址 |
| --- | --- | --- | --- |
| **EOA** | `0` | 独立钱包——您支付自己的 gas | 您的 EOA 钱包地址 |
| **POLY_PROXY** | `1` | 现有 Polymarket 代理钱包流程 | 您的代理钱包地址 |
| **GNOSIS_SAFE** | `2` | 现有 Gnosis Safe 钱包流程 | 您的 Safe 钱包地址 |
| **POLY_1271** | `3` | 新 API 用户的存款钱包流程 | 您的存款钱包地址 |

### 创建订单

Polymarket 上的所有订单都表示为 **限价单**。市价单通过以可成交价格提交限价单来支持——您的订单立即以订单簿上最佳可用价格执行。

#### 订单类型

| 类型 | 行为 | 用例 |
| --- | --- | --- |
| **GTC** | 撤销前有效——在订单簿上停留直到成交或取消 | 限价单默认 |
| **GTD** | 指定日期前有效——在指定过期时间前有效 | 在已知事件前自动过期 |
| **FOK** | 全部成交或取消——必须立即全部成交，否则取消 | 全部或无市价单 |
| **FAK** | 成交并取消——立即成交可用部分，取消其余 | 可接受部分成交的市价单 |

#### 限价单示例

TypeScript：
```typescript
import { ClobClient, Side, OrderType } from "@polymarket/clob-client-v2";

const response = await client.createAndPostOrder(
  {
    tokenID: "TOKEN_ID",
    price: 0.5,
    size: 10,
    side: Side.BUY,
  },
  {
    tickSize: "0.01",
    negRisk: false,
  },
  OrderType.GTC,
);

console.log("Order ID:", response.orderID);
console.log("Status:", response.status);
```

Python：
```python
from py_clob_client_v2 import OrderArgs, OrderType, PartialCreateOrderOptions
from py_clob_client_v2.order_builder.constants import BUY

response = client.create_and_post_order(
    OrderArgs(
        token_id="TOKEN_ID",
        price=0.50,
        size=10,
        side=BUY,
    ),
    options=PartialCreateOrderOptions(tick_size="0.01", neg_risk=False),
    order_type=OrderType.GTC
)
```

#### 市价单

市价单使用 FOK 或 FAK 类型立即对停留流动性执行：

```typescript
import { Side, OrderType } from "@polymarket/clob-client-v2";

// FOK 买入：正好花费 $100 或完全取消
const buyOrder = await client.createMarketOrder(
  {
    tokenID: "TOKEN_ID",
    side: Side.BUY,
    amount: 100, // 美元金额
    price: 0.5, // 最差价格限制（滑点保护）
  },
  { tickSize: "0.01", negRisk: false },
);
await client.postOrder(buyOrder, OrderType.FOK);
```

- **FOK** — 全部成交或取消整个订单
- **FAK** — 成交可用部分，取消其余

#### 批量订单

在单个请求中放置最多 **15 个订单**：

```typescript
import { OrderType, Side, PostOrdersArgs } from "@polymarket/clob-client-v2";

const orders: PostOrdersArgs[] = [
  {
    order: await client.createOrder(
      {
        tokenID: "TOKEN_ID",
        price: 0.48,
        side: Side.BUY,
        size: 500,
      },
      { tickSize: "0.01", negRisk: false },
    ),
    orderType: OrderType.GTC,
  },
  {
    order: await client.createOrder(
      {
        tokenID: "TOKEN_ID",
        price: 0.52,
        side: Side.SELL,
        size: 500,
      },
      { tickSize: "0.01", negRisk: false },
    ),
    orderType: OrderType.GTC,
  },
];

const response = await client.postOrders(orders);
```

### 取消订单

所有取消端点都需要 [L2 认证](#认证)。

#### 取消单个订单

```typescript
const resp = await client.cancelOrder("0xb816482a...");
console.log(resp);
// { canceled: ["0xb816482a..."], not_canceled: {} }
```

#### 取消多个订单

```typescript
const resp = await client.cancelOrders(["0xb816482a...", "0xc927593b..."]);
```

#### 取消所有订单

```typescript
const resp = await client.cancelAll();
```

#### 按市场取消

```typescript
const resp = await client.cancelMarketOrders({
  market: "0xbd31dc8a...", // 可选：条件 ID
  asset_id: "52114319501245...", // 可选：特定代币
});
```

### 费用结构

Polymarket 在某些市场收取小额吃单费。费用由协议在撮合时设定——您不需要在订单中包含费用信息。

#### 费用公式

```
fee = C × feeRate × p × (1 - p)
```

其中 **C** = 交易的股份数量，**p** = 股份价格。

**做市商从不收费。** 只有吃单方支付费用。

#### 按类别的费用率

| 类别 | 吃单费率 | 做市商返佣 |
| --- | --- | --- |
| 加密货币 | 0.07 | 20% |
| 体育 | 0.03 | 25% |
| 金融 | 0.04 | 25% |
| 政治 | 0.04 | 25% |
| 经济 | 0.05 | 25% |
| 文化 | 0.05 | 25% |
| 天气 | 0.05 | 25% |
| 其他/通用 | 0.05 | 25% |
| 科技 | 0.04 | 25% |
| 地缘政治 | 0 | — |

> 地缘政治和世界事件市场是免费的。Polymarket 不收取费用，也不从这些市场的交易活动中获利。

---

## Builder 程序

### Builder 概述

**Builder** 是通过您的系统将用户订单路由到 Polymarket 的个人、团体或组织。如果您创建了一个允许用户通过您的系统在 Polymarket 上交易的平台，这个程序适合您。

#### 程序福利

| 福利 | 描述 |
| --- | --- |
| **Relayer 访问** | 免费 gas 的钱包部署、授权、订单执行和 CTF 操作 |
| **交易量追踪** | 所有订单归因于您的 Builder 配置文件 |
| **排行榜** | 在 builders.polymarket.com 上公开展示 |
| **支持** | Telegram 频道和工程支持（Verified+） |

#### 如何工作

1. **用户下单** — 用户通过您的应用下单
2. **附加 Builder 代码** — 您的应用将您的 `builderCode` 添加到订单结构中
3. **提交到 CLOB** — 订单提交到 Polymarket 的 CLOB——builder 代码作为签名订单的一部分在链上序列化
4. **交易执行** — Polymarket 匹配订单并支付链上操作的 gas 费用
5. **交易量归因** — 每笔附加了您的代码的匹配交易的交易量都归因于您的 Builder 账户

#### 开始使用

1. **创建 Builder 配置文件** — 前往 polymarket.com/settings?tab=builder 并复制您的 builder 代码
2. **附加您的 Builder 代码** — 在您提交的每个订单上传递 `builderCode`
3. **启用无 Gas 交易** — 使用 Relayer Client 进行免费 gas 的钱包部署和链上操作
4. **跟踪表现** — 在 Builder Leaderboard 上监控您的交易量

### Builder 代码

您的 **Builder 代码** 是一个 `bytes32` 标识符，将通过您的应用路由的订单归因于您的 Builder 配置文件。将其附加到您提交的每个订单上。

#### 获取您的 Builder 代码

在您的配置文件的 **Builder Code** 部分，复制 `bytes32` 值。它看起来像：

```
0x0000000000000000000000000000000000000000000000000000000000000001
```

#### 使用您的 Builder 代码

```typescript
const response = await client.createAndPostOrder(
  {
    tokenID: "0x...",
    price: 0.55,
    size: 100,
    side: Side.BUY,
    builderCode: process.env.POLY_BUILDER_CODE!,
  },
  { tickSize: "0.01", negRisk: false },
);
```

### Builder 费用

CLOB V2 引入了一个费用层，让 builder 从通过其应用路由的每笔订单中赚取费用。当 builder 将其唯一的 **builder 代码** 附加到订单并且该订单匹配时，**builder 费用** 会与任何平台费用一起收取。

#### 费用率限制

| 参数 | 默认值 | 最大值 |
| --- | --- | --- |
| 吃单费率 | 0 bps (0%) | 100 bps (1%) |
| 做市费率 | 0 bps (0%) | 50 bps (0.5%) |
| 粒度 | — | 1 bp (0.01%) |

#### SDK 集成

传递 `builderCode` 在您的应用提交的每个订单上。这是交易归因于您的配置文件的方式。

```typescript
const response = await client.createAndPostOrder(
  {
    tokenID: "0x123...",
    price: 0.55,
    size: 100,
    side: Side.BUY,
    expiration: 1714000000,
    builderCode: process.env.POLY_BUILDER_CODE,
  },
  { tickSize: "0.01", negRisk: false },
  OrderType.GTC,
);
```

---

## 做市商指南

### 做市商概述

Polymarket 上的做市商 (MM) 是通过持续发布买卖订单为预测市场提供流动性的交易者。通过铺设价差，做市商使其用户能够高效交易，同时赚取价差作为承担风险的补偿。

#### 快速参考

| 操作 | 工具 | 文档 |
| --- | --- | --- |
| 存入 pUSD | Bridge API | [Bridge](#) |
| 批准代币 | Relayer Client | [开始使用](#) |
| 发布限价单 | CLOB REST API | [创建订单](#) |
| 监控订单簿 | WebSocket | [WebSocket](#) |
| 拆分 pUSD 为代币 | CTF / Relayer | [库存管理](#) |
| 合并代币为 pUSD | CTF / Relayer | [库存管理](#) |

#### 风险

> 小心管理价差——如果您的买入价高于卖出价（"负价差"或"交叉市场"），您将在每次成交时亏损。在提交前始终验证您的报价价格。

### 做市商返佣

Polymarket 在多个市场类别收取吃单费。费用由协议在撮合时确定，并资助 **做市商返佣** 计划，该计划每日向流动性提供者支付 USDC 返佣。

#### 返佣如何工作

- **每日以 USDC 支付**：返佣每天计算并分发。
- **基于表现**：您根据您提供的被实际成交的流动性份额赚取返佣。

#### 按类别的返佣率

| 类别 | 做市商返佣 | 分配方式 |
| --- | --- | --- |
| 加密货币 | 20% | 费用曲线加权 |
| 体育 | 25% | 费用曲线加权 |
| 金融 | 25% | 费用曲线加权 |
| 政治 | 25% | 费用曲线加权 |
| 经济 | 25% | 费用曲线加权 |
| 地缘政治 | — | 免费 |

---

## TypeScript SDK

统一的 TypeScript SDK 让您在 Polymarket 发现、市场数据、交易、账户数据和实时流之间拥有一致的界面。

### 安装

```bash
pnpm add @polymarket/client@beta
```

### 创建公开客户端

```typescript
import { createPublicClient } from "@polymarket/client";

const client = createPublicClient();
```

### 获取市场

```typescript
const markets = client.listMarkets({
  closed: false,
  pageSize: 5,
});

const firstPage = await markets.firstPage();

for (const market of firstPage.items) {
  // market: Market
}
```

### 分页模式

```typescript
const markets = client.listMarkets({
  closed: false,
  pageSize: 10,
});

for await (const page of markets) {
  // page.items: Market[]
}
```

### 市场数据

```typescript
const market = await client.fetchMarket({
  url: "https://polymarket.com/market/eth-flipped-in-2026",
});

const book = await client.fetchOrderBook({
  tokenId: market.outcomes.yes.tokenId!,
});

const buyPrice = await client.fetchPrice({
  tokenId: market.outcomes.yes.tokenId!,
  side: OrderSide.BUY,
});

const midpoint = await client.fetchMidpoint({
  tokenId: market.outcomes.yes.tokenId!,
});
```

### 创建安全客户端

```typescript
import { createSecureClient } from "@polymarket/client";
import { privateKey } from "@polymarket/client/viem";

const secureClient = await createSecureClient({
  wallet: "YOUR_POLYMARKET_WALLET_ADDRESS",
  signer: privateKey(process.env.PRIVATE_KEY),
});
```

### 下单

```typescript
import { OrderSide } from "@polymarket/client";

const response = await secureClient.placeLimitOrder({
  tokenId: market.outcomes.yes.tokenId!,
  side: OrderSide.BUY,
  price: 0.52,
  size: 10,
});

if (response.ok) {
  // response.orderId: string
} else {
  // response.code: OrderResponseErrorCode
  // response.message: string
}
```

### 管理订单

```typescript
const order = await secureClient.fetchOrder({
  orderId,
});

const response = await secureClient.cancelOrder({
  orderId,
});
```

### 持仓生命周期

```typescript
const handle = await secureClient.splitPosition({
  conditionId: market.conditionId!,
  amount: 1n,
});

const outcome = await handle.wait();
```

---

## API 端点

### 主要端点

| API | 基础 URL | 用途 |
| --- | --- | --- |
| **Gamma API** | `https://gamma-api.polymarket.com` | 市场元数据、事件、标签 |
| **CLOB API** | `https://clob.polymarket.com` | 交易、订单、成交 |
| **Data API** | `https://data-api.polymarket.com` | 价格历史、订单簿数据 |
| **Bridge API** | `https://bridge.polymarket.com` | 跨链存取款 |

### 常用端点

#### 获取市场列表
```
GET https://gamma-api.polymarket.com/markets
```

#### 获取单个市场
```
GET https://gamma-api.polymarket.com/markets/{id}
```

#### 获取事件
```
GET https://gamma-api.polymarket.com/events
```

#### 获取订单簿
```
GET https://clob.polymarket.com/book
```

#### 下单
```
POST https://clob.polymarket.com/order
```

#### 取消订单
```
DELETE https://clob.polymarket.com/order
```

### WebSocket 端点

```
wss://ws-subscriptions-clob.polymarket.com/ws
```

用于实时订单簿、价格和市场生命周期更新。

---

## 合约地址

### 主要合约 (Polygon 主网)

| 合约 | 地址 |
| --- | --- |
| **CTF Exchange** | `0x4bFbE6128c33a8B96c85dD7f1fC9693D9tD72F7` |
| **Conditional Tokens** | `0x7C07F7aBf8efD2CaB8bCc74080B3265341D6A56` |
| **pUSD** | `0xD056bFbC9a74fFAEdD3F33Ab23c83B3597c17f1C` |
| **CollateralOnramp** | `0x93070a847efEf7F70739046A929D47a521F5B8ee` |
| **UmaCtfAdapter v3.0** | `0x157Ce2d672854c848c9b79C49a8Cc6cc89176a49` |

---

## 资源

- **UMA 预言机门户**: https://oracle.uma.xyz/
- **UMA 文档**: https://docs.uma.xyz/
- **Polymarket Discord**: https://discord.com/invite/polymarket
- **Builder 排行榜**: https://builders.polymarket.com
- **帮助台**: https://help.polymarket.com
- **状态页面**: https://status.polymarket.com

---

*文档基于 Polymarket 官方文档翻译，最后更新：2026年5月*
