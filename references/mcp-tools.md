# Luckin MCP tool reference

Use the configured `my-coffee` streamable HTTP MCP server.

## Store and product discovery

- `queryShopList`
  - Required: `longitude`, `latitude`
  - Optional: `deptName`
  - Use a known store coordinate or a location near the requested store. Verify `deptName`, `address`, `workStatus`, hours, `deptId`, longitude, and latitude from the result.
- `searchProductForMcp`
  - Required: `deptId`, the user’s original request in `query`
  - Returns product candidates with `productId`, `skuCode`, attributes, initial price, and estimated price.
- `queryProductDetailInfo`
  - Required: `deptId`, `productId`
- `switchProduct`
  - Required: `deptId`, `productId`, `skuCode`, `attrOperationParam`, `amount`
  - Use only to change an attribute when the matched SKU does not already satisfy the request.

## Order lifecycle

- `previewOrder`
  - Required: `deptId`, `productList`
  - Each product: `amount`, `productId`, `skuCode`
  - Retain the returned `couponCodeList`, exact product attributes, original total, discounted total, and store coordinates.
- `createOrder`
  - Required: `deptId`, `productList`, `longitude`, `latitude`
  - Pass `couponCodeList` from the immediately preceding preview when available.
  - Optional: `remark`
  - Returns `orderIdStr`, `discountPrice`, `payOrderUrl`, and `payOrderQrCodeUrl`.
- `queryOrderDetailInfo`
  - Required: `orderId`
- `cancelOrder`
  - Required: `orderId`

## Guardrails

- Preview immediately before create; do not reuse stale prices or coupons.
- Use coordinates returned by the resolved store for order creation.
- Treat order creation as successful only when the MCP response reports success and returns an order ID.
- Treat QR URLs and tokens as temporary payment data. Download for display but never store them in the ledger.
