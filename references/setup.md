# First-use setup

Use this guide only when the Luckin MCP is missing, disabled, unauthenticated, or not bound to the current user.

Start with the visible status: `尚未连接瑞幸账户，请先完成登录和授权。`

## Security boundary

- Each user must create and use their own Luckin authorization.
- Never package a bearer token, authorization header, phone number, cookie, order ID, store, location, or user preference inside this skill.
- Never package local ledgers, QR images, screenshots, copied MCP responses, host configuration files, or machine-specific paths inside this skill.
- Never write credentials to a ledger, source file, shared document, chat response, or repository.
- Prefer the host application’s secret/header field or environment-variable support.
- Do not echo credentials in commands or logs.
- If a credential is accidentally shared, ask the user to revoke or regenerate it on the official Luckin page.

## Common binding flow

1. Open `https://open.lkcoffee.com/mcp`.
2. Sign in to the user’s own Luckin account and complete any verification or consent shown by Luckin.
3. Create or copy the user-specific MCP connection details supplied by the official page.
4. Add a streamable HTTP MCP named `my-coffee` with endpoint:
   `https://gwmcp.lkcoffee.com/order/user/mcp`
5. Put the user-specific authorization value in the host’s protected request-header or secret field. Do not paste it into the skill.
6. Enable/trust the connector, then reload the task or restart the host if the tools do not appear.
7. Test with a read-only store query. Do not create an order during connection testing.

## Codex

1. Open Codex MCP/plugin settings or use the supported MCP configuration flow.
2. Add the streamable HTTP server as `my-coffee`.
3. Store authorization using a protected bearer-token environment variable or protected header setting when available.
4. Reload Codex or start a new task.
5. Confirm that the Luckin store, product, preview, and order tools are available.

Do not commit `.codex/config.toml` or any file containing user authorization.

## WorkBuddy

1. Open **连接器** or **MCP 管理**.
2. Choose **自定义连接器 / 添加 MCP**.
3. Select streamable HTTP and enter the endpoint from the common flow.
4. Add the authorization value in WorkBuddy’s request-header/secret field.
5. Enable the connector and complete any trust prompt.
6. Return to the conversation or restart WorkBuddy if needed, then run the read-only connection test.

WorkBuddy supports visual MCP configuration and custom connector request headers. Keep the connector private to the user or intended workspace.

## Finish onboarding

After the read-only test succeeds:

1. Say: `瑞幸账户连接成功。`
2. Ask for a store name or approximate location to locate stores.
3. Ask whether the user wants pickup or delivery; delivery may require additional address data.
4. Explain that orders priced above ¥9.90 require confirmation.
5. Ask whether to keep a private local ledger. Default to no ledger when the storage location is shared or unclear.
