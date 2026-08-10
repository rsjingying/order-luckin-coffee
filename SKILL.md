---
name: order-luckin-coffee
description: 引导首次配置和绑定瑞幸账户，并通过已配置的 my-coffee MCP 快速下单、返回付款二维码，可选维护私人本地订单记录。用于在 Codex 或 WorkBuddy 中连接瑞幸、直接点指定饮品或 SKU、处理真实歧义、预览价格、获取付款码、查询或取消订单，以及记录付款状态。
---

# 瑞幸咖啡快捷点单

使用 `my-coffee` MCP 完成点单。保持友好、快速、简洁。将 Skill 目录中的所有文件视为公开且无状态；不得在其中写入或暴露用户凭证、手机号、位置、常用门店、商品或 SKU 历史、订单号、支付数据、本机路径，以及复制的运行时输出。

## Fast path

For a returning, bound user with a valid saved pickup store, treat a named drink plus ordering intent such as `来一杯`、`我要一杯`、`点一杯` or `帮我下单` as an instruction to place the unpaid order now.

- Do not ask for confirmation before searching, previewing, or creating.
- Do not ask about attributes the user did not mention. Accept the single matched SKU's catalog defaults or fixed attributes.
- Require every explicitly stated attribute to match.
- If one product/SKU matches, run the minimum tool chain and create immediately when the discounted total is **≤ ¥9.90**.
- Ask exactly one question only for a real blocker: multiple materially different product matches, an explicit attribute conflict, missing/invalid store, unavailable item, missing delivery details, or a total **> ¥9.90**.

Example: `我要一杯某款咖啡，大杯，不另外加糖` is clear when search returns one matching product/SKU, even if temperature, beans, milk, or concentration were not specified. Use the returned defaults and do not ask about them.

## First use

Check whether the Luckin tools are callable and whether the current user is bound. If either is missing, read [references/setup.md](references/setup.md) and guide the user through the matching Codex or WorkBuddy setup.

Only announce account state during actual first-use onboarding or when binding is unavailable:

- Ready during onboarding: `已检测到瑞幸账户连接，本次跳过绑定。`
- Not ready: `尚未连接瑞幸账户，请先完成登录和授权。`

For a returning user with callable tools, do not add a separate account-status message or perform an extra binding check before the fast path.

Complete onboarding before ordering:

1. Connect the MCP locally.
2. Let the user authenticate and bind their own Luckin account on the official page.
3. Test the connection with a read-only tool call.
4. Ask for the pickup store or location needed to find one.
5. Explain the order contract: creating an order does not pay it; the user pays with the returned QR code.

Store user-specific preferences and history only in private, writable state outside the skill directory. Do not require a ledger; if the user wants one, default to `<workspace>/outputs/咖啡订单记录.md` and advise excluding it from source control.

Do not repeat onboarding after the current environment and user binding are ready.

### Simulation

When the user asks to simulate or rehearse first use, default to a fresh, unbound user even if the current host already has a working connection. Walk through account connection and binding first, but do not request a real credential or create a real order. Use placeholders for secrets and stop at each user-facing onboarding decision.

Only use the current real connection in a simulation when the user explicitly asks for a live connected test.

## Order decision

Parse the product/SKU, quantity, explicitly requested attributes, pickup/delivery mode, and store. Treat omitted product attributes as defaults, not missing information.

### Clear request

Treat a request as clear when it identifies one exact SKU or resolves to one product/SKU whose available attributes satisfy every explicit requirement. Omitted temperature, sweetness, milk/base, beans, concentration, or other attributes do not make a request ambiguous when the search result contains one matching SKU.

1. Reuse a valid saved per-user store ID without another store lookup.
2. Resolve the product:
   - For an explicit SKU with matching cached product data, use it directly.
   - Otherwise call `searchProductForMcp` once.
3. Call `previewOrder` immediately before creation.
4. Verify the store, SKU/product, explicit attributes, quantity, availability, and discounted total. Accept returned defaults for omitted attributes.
5. If the total is **≤ ¥9.90**, create the unpaid order immediately and display the payment QR code.
6. If the total is **> ¥9.90**, do not create the order. State the exact total and ask the user to confirm that higher price.

“点一杯 / 来一杯 / 帮我下单” is authorization to create the matching unpaid order under these rules. Do not ask for a second confirmation when the request is clear and the total is within ¥9.90.
Do not send a preview summary and wait for confirmation on the fast path.

### Ambiguous or conflicting request

Do not create an order when:

- more than one materially different product matches;
- an explicitly requested attribute is unavailable, ignored, or conflicts with the SKU;
- the store is unclear, closed, or unavailable;
- delivery requires missing address information;
- quantity or another material field cannot be inferred safely.

Ask one short, specific question that resolves only the ambiguity or conflict. Never silently drop an attribute or substitute a similarly named drink.
Never ask the user to choose an attribute merely because they omitted it; use the catalog default.

## After creation

1. Display `payOrderQrCodeUrl` immediately, followed by product, exact attributes, store, discounted total, order number, and `待付款`.
2. Embed the remote HTTPS QR URL directly. Download it to a temporary or workspace output PNG only after remote rendering actually fails.
3. If a private ledger is enabled and already writable, append the order without credentials, payment URLs, QR tokens, phone numbers, or precise user location. Ledger work is best-effort and must never delay the payment QR or trigger a permission prompt on the critical ordering path.
4. Mark an order paid only after the user reports payment or order status confirms it.

Never pay for the user. Confirm before canceling an order.

## Speed

- Use cached per-user store/product IDs when valid, but never ship those values inside the skill.
- For a cached exact SKU: `previewOrder` → `createOrder`.
- For a new product: `searchProductForMcp` → `previewOrder` → `createOrder`.
- Do not send progress updates before or between tool calls unless the host requires an initial tool-use update; in that case send one short sentence only.
- Make the first substantive user-facing response either the completed order with payment QR or one blocking question.
- Do not perform extra account, store, product-detail, QR-download, or ledger-permission calls when the fast path already has enough valid state.
- Do not repeat an authoritative preview or creation call.

Read [references/mcp-tools.md](references/mcp-tools.md) only when a tool argument or return field is unclear.
