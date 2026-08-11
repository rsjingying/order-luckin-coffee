# 瑞幸咖啡快捷点单 Skill

一个面向 Codex 和 WorkBuddy 的瑞幸咖啡点单 Skill。连接用户自己的 `my-coffee` MCP 后，可以通过自然语言匹配饮品、预览优惠价、创建待付款订单并展示付款二维码。

> 本项目不会替用户付款。账号授权、下单和支付均由用户自己的瑞幸账户完成。

## 功能

- 首次使用时引导配置 MCP、登录并绑定用户自己的瑞幸账户
- 已绑定用户可直接用自然语言点指定饮品或 SKU
- 明确需求走快捷流程：商品匹配 → 订单预览 → 创建订单 → 展示付款码
- 未指定的温度、奶基、咖啡豆等属性采用唯一匹配 SKU 的默认配置
- 只有商品存在真实歧义、明确规格冲突、门店不可用或配送信息缺失时才询问
- 优惠后不超过 ¥9.90 时直接创建待付款订单；超过 ¥9.90 时先征求确认
- 可选维护私人本地订单记录，且不会将个人数据写入 Skill 目录

## 安装

### Codex

将仓库克隆或下载到 Codex 的 Skills 目录：

```bash
git clone https://github.com/rsjingying/order-luckin-coffee.git ~/.codex/skills/order-luckin-coffee
```

重新启动 Codex 或新建任务，让 Codex 重新发现 Skill。

### WorkBuddy

下载本仓库，将整个 `order-luckin-coffee` 文件夹导入 WorkBuddy 支持的 Skill 目录或 Skill 管理界面。目录结构需要完整保留。

## 首次绑定

1. 打开[瑞幸咖啡 AI 开放平台](https://open.lkcoffee.com/mcp)。
2. 使用自己的瑞幸账户登录，并完成页面要求的验证和授权。
3. 在 Codex 或 WorkBuddy 中添加 streamable HTTP MCP：
   - 名称：`my-coffee`
   - 地址：`https://gwmcp.lkcoffee.com/order/user/mcp`
4. 将用户自己的授权值保存到宿主应用提供的受保护请求头或 Secret 配置中。
5. 重新加载应用，并通过只读门店查询确认连接正常。
6. 告诉助手常用自提门店，或提供用于查找门店的大致位置。

不要把 Authorization、Bearer Token、手机号、Cookie 或其他账号信息提交到 GitHub、写进 Skill 文件或发送给其他人。每位使用者都必须配置自己的授权。

## 使用示例

```text
我要一杯大杯冰美式，不另外加糖
```

```text
来一杯大杯热拿铁
```

```text
查询刚才的订单
```

```text
我已经付款了，帮我记录一下
```

当需求明确且优惠价不超过 ¥9.90 时，Skill 会直接创建待付款订单并返回二维码，不再进行二次确认。

## 点单与支付边界

- 创建订单不等于付款，最终支付由用户扫码完成。
- 优惠券和最终价格以创建订单前的实时预览为准。
- 价格超过 ¥9.90 时不会自动创建订单。
- 取消订单前必须再次确认。
- 只有用户主动说明已付款，或订单状态查询确认付款成功后，才会记录为已付款。

## 隐私与安全

Skill 本身保持公开、无状态，不包含任何个人门店、位置、订单、SKU 历史、付款码或授权信息。

可选订单记录应保存在工作区的私人目录中，例如：

```text
<workspace>/outputs/咖啡订单记录.md
```

不要将该记录文件提交到公开仓库。

## 目录结构

```text
order-luckin-coffee/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── mcp-tools.md
    └── setup.md
```

- `SKILL.md`：核心点单流程和安全规则
- `agents/openai.yaml`：Skill 展示信息及 MCP 依赖声明
- `references/setup.md`：Codex 与 WorkBuddy 的首次绑定说明
- `references/mcp-tools.md`：瑞幸 MCP 工具参数和调用约束

## 常见问题

### 为什么提示“用户上限”？

这通常是瑞幸 MCP 开放平台的接入或绑定名额限制，不是 Skill 的使用次数限制。请先确认使用者正在使用自己的瑞幸账户和授权；如果独立授权仍提示上限，需要等待平台开放新名额。

### 为什么没有显示付款二维码？

远程图片可能被宿主应用拦截。Skill 会在远程二维码无法显示时，将付款码下载到临时目录或工作区输出目录，再以内嵌本地图片的方式展示。

### 为什么没有直接下单？

常见原因包括价格超过 ¥9.90、商品匹配到多个结果、明确规格不可用、门店停业或配送信息不完整。Skill 会只询问解决当前阻塞所需的一个问题。
