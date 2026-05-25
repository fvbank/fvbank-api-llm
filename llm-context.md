# FV Bank Merchant APIs — LLM Reference

**Purpose:** Single source of truth for LLM agents integrating FV Bank Merchant Partner APIs.  
**Do not:** invent endpoints, field names, enum values, or JSON examples that are not defined below.

---

## Rules for LLM agents (read first)

1. **Do not use the docs URL as the API host.** `https://docs.apis.fvbank.us` is documentation only, not where you send API requests.
2. **Confirm the live API host** with FV Bank / your Postman environment (common pattern: `https://apis.fvbank.us` with paths prefixed `/v2/...`).
3. **Authenticate before any secured call:** `GET /v2/auth` → use returned `SessionToken` on all other endpoints (15-minute validity; same client IP as auth).
4. **Dynamic schemas:** For beneficiary, payment instrument, and some payment bodies, **always call the matching `get-required-fields` endpoint first** and send **only** field names returned there. Never guess field names from “attached examples” (they are not in this file).
5. **Preview before submit** when a `preview` endpoint exists for the same flow.
6. **Check `availableBalance`** (not total `balance`) before outbound payments.
7. **Beneficiary must be enabled** before bank payment (`Status` / enabled state per your account — see change-status values `Active` / `Disable`).
8. **Upload files first** when `SupportingDocument` or KYC file IDs are required; use `POST /v2/files/upload`.
9. If a lookup endpoint is listed under [External / missing from export](#external--missing-from-export), **do not invent its path** — ask the user or use the official Postman collection.

---

## Environments

| Role | URL |
|------|-----|
| Human-readable docs | `https://docs.apis.fvbank.us/` |
| API host (requests) | **Confirm with FV Bank** — not the docs host above |

All paths below are relative to the API host, e.g. `{API_HOST}/v2/auth`.

---

## Authentication

### Step 1 — Build client JWT (before calling `/v2/auth`)

- Algorithm: **HS256**
- Sign with the **client secret** shared by FV Bank.
- Send in header: **`X-AUTH-TOKEN`** (value = signed JWT).

**JWT payload:**

```json
{
  "ClientID": "YOUR_CLIENT_ID",
  "iat": <current_unix_timestamp>,
  "exp": <current_unix_timestamp + 2592000>
}
```

`exp` = `iat + (30 × 24 × 60 × 60)` seconds (30 days) for the client JWT used only to obtain a session.

### Step 2 — Get session token

**`GET /v2/auth`**

| Header | Required | Description |
|--------|----------|-------------|
| X-AUTH-TOKEN | Yes | HS256 JWT as above |

**Success response envelope:**

| Field | Type | Description |
|-------|------|-------------|
| ResponseCode | integer | HTTP-style result code for the API call |
| ResponseMessage | string | Message text |
| ResponseData | object | `{ "SessionToken": string }` |

- **`SessionToken` validity:** 15 minutes.
- **IP binding:** Secured endpoints must be called from the **same IP** used for `/v2/auth`.
- **Refresh:** Other responses may include header `x-refresh-token` when the session is within **2 minutes** of expiry; replace the current session token with that value.

### Step 3 — Secured endpoints

- Use **`SessionToken`** as **Bearer** token (per endpoint security: Bearer Auth).
- On 401 / session errors: re-run Step 1–2 from the same IP.

---

## Standard response envelope

Most endpoints return:

| Field | Type | Description |
|-------|------|-------------|
| ResponseCode | integer | API result code |
| ResponseMessage | string | Human-readable message |
| ResponseData | object / array | Endpoint-specific payload |

Field name is **`ResponseData`** (camelCase). Some legacy tables say `Response Data` — treat them as the same.

---

## Integration workflows (use-case order)

### A — Outbound bank payment (domestic / international wire)

1. `GET /v2/auth`
2. `GET /v2/account/balance` → ensure sufficient **`availableBalance`**
3. `POST /v2/files/upload` (if supporting document required) → obtain **File ID**
4. `POST /v2/beneficiary/get-required-fields` → `POST /v2/beneficiary/create`
5. `POST /v2/payment-instrument/get-required-fields` → `POST /v2/payment-instrument/create` (add `additional_info` only if bank lookup fails — see endpoint)
6. Resolve **Purpose** from **Get Payment Purpose** lookup (path not in this export — see [External](#external--missing-from-export))
7. `POST /v2/payment/bank/preview` → validate fees and details
8. `POST /v2/payment/bank` → returns **TransactionNumber**
9. `GET /v2/transactions/details/{transactionNumber}` for status

### B — Cross-border payment (SEPA / Faster Payments / GBP, CAD, AED, BRL Wire & Domestic)

1. `GET /v2/auth`
2. `GET /v2/account/balance` → ensure sufficient **`availableBalance`** (USD source funding)
3. `POST /v2/files/upload` (only if amount is above the supporting-document threshold) → obtain **File ID**
4. `POST /v2/beneficiary/get-required-fields` → `POST /v2/beneficiary/create`
5. `POST /v2/payment-instrument/get-required-fields` → `POST /v2/payment-instrument/create`
   - For cross-border types, required fields are **dynamic** (resolved from the gateway/provider config — Thunes / Convera / Visa). Always send only the fields returned by `get-required-fields`.
   - `Beneficiary_Bank` is auto-selected for **Faster Payments** when omitted and validated against the available payer list for other cross-border types.
6. `POST /v2/cross-border/preview` → returns FX rate, fees, source/destination amounts, and an internal `QuoteId`
7. `POST /v2/cross-border` to execute (no `QuoteID` is sent by client — the server fetches a fresh quote at execute time)
8. Track via `GET /v2/transactions/details/{transactionNumber}`

**Notes:**

- `DestinationCurrency` is **inferred** from the payment instrument's payment type when not provided (e.g. `EUR` for SEPA, `GBP` for Faster Payments / GBP Wire, `CAD`, `AED`, `BRL`).
- Funding leg is always **USD** from the merchant account; `DestinationAmount` is in the destination currency.
- Provider (Thunes / Convera / Visa) selection, FX, payer/quote, and balance checks are handled server-side.

### C — Virtual account on existing beneficiary

1. `POST /v2/beneficiary/get-required-fields-for-virtual-account`
2. `POST /v2/files/upload` for document file IDs (`customField` per upload table)
3. `POST /v2/beneficiary/add-virtual-account/{beneficiaryId}`

### D — Custody (digital asset)

1. `POST /v2/custody/status` / `POST /v2/custody/apply` as needed
2. `POST /v2/custody/withdraw/preview` → `POST /v2/custody/withdraw/transfer`

---

## Account

### `GET /v2/account/balance`

Returns **balance**, **reserved**, and **available**. Use **`availableBalance`** before sending payments.

- **Reserved:** amounts pending bank/payer authorization.
- **Available:** spendable balance.
- **Balance:** reserved + available.

**Auth:** Bearer (SessionToken)

---

### `GET /v2/account/deposit/instructions`

Deposit instructions for funding the merchant account.

**Auth:** Bearer

---

## Beneficiary

### `POST /v2/beneficiary/get-required-fields`

| Body field | Type | Required | Values |
|------------|------|----------|--------|
| BeneficiaryType | string | Yes | `Individual`, `Business` |

**ResponseData:** list of required fields for create — use **exact** names in create request.

---

### `POST /v2/beneficiary/create`

Creates a beneficiary. **Request body fields come only from get-required-fields** (dynamic schema).

**Note:** If `Beneficiary_Document` is included and Virtual Account service is enabled, a virtual account may be created automatically.

**ResponseData:** `{ "BeneficiaryID": string }`

---

### `POST /v2/beneficiary/get-required-fields-for-virtual-account`

| Body field | Type | Required | Values |
|------------|------|----------|--------|
| BeneficiaryType | string | Yes | `Individual`, `Business` |

**ResponseData:** required fields to add a virtual account to an **existing** beneficiary.

---

### `POST /v2/beneficiary/add-virtual-account/{beneficiaryId}`

| Body field | Type | Required | Notes |
|------------|------|----------|-------|
| Beneficiary_Document | object | Yes | Shape from get-required-fields-for-virtual-account |
| Beneficiary_Type | string | Yes | `individual` or `business` |
| Beneficiary_DOB | date | Yes (individual) | `YYYY-MM-DD` |
| ID_Type | string | Conditional (individual VAN) | `passport`, `Driving_License` |
| Document_Type | string | Conditional (business VAN) | `Proof_Of_Business_Registration`, `Certificate_Of_Incorporation`, `Business_Registration_Certificate`, `Articles_Of_Incorporation`, `Bylaws`, `Partnership_Agreements`, `Operating_Agreement` |

Use uploaded **File IDs** for document fields per upload mapping table.

**ResponseData:** success message / beneficiary update confirmation.

---

### `POST /v2/beneficiary/list`

| Body field | Type | Required | Default / notes |
|------------|------|----------|-----------------|
| PageNumber | integer | No | Pagination |
| PageSize | integer | No | Default **40** |

**ResponseData:** list of active beneficiaries.

---

### `GET /v2/beneficiary/{beneficiaryId}`

**Path:** `beneficiaryId` — beneficiary ID string.

**ResponseData:** beneficiary details.

---

### `POST /v2/beneficiary/change-status`

| Body field | Type | Values |
|------------|------|--------|
| BeneficiaryID | string | Beneficiary ID |
| Status | string | `Active`, `Disable` |

**Note:** HTTP 400 with `"Permission Denied"` if requested status equals current status.

---

## Payment instrument

### `POST /v2/payment-instrument/get-required-fields`

| Body field | Type | Required | Notes |
|------------|------|----------|-------|
| PaymentType | string | Yes | Valid values from **Get Payment Types** lookup (not in this export) |

---

### `POST /v2/payment-instrument/create`

Dynamic fields from get-required-fields.

**Optional `additional_info`** (object) — required **only when** routing/SWIFT lookup cannot resolve the bank:

| Key | Description |
|-----|-------------|
| Bank_Name | |
| Bank_Address | |
| Bank_City | |
| Bank_State | |
| Bank_Postal_Code | |
| Bank_Country | e.g. `US` |

Use **Get Bank Details** lookup when available (not in this export).

**ResponseData:** `{ "PaymentInstrumentId": string }`

---

### `POST /v2/payment-instrument/list`

| Body field | Type | Required |
|------------|------|----------|
| BeneficiaryId | string | Yes |
| PageNumber | integer | No |
| PageSize | integer | No (default 40) |

---

### `GET /v2/payment-instrument/{paymentInstrumentId}`

**ResponseData:** payment instrument details (not beneficiary details).

---

### `POST /v2/payment-instrument/change-status`

| Body field | Type | Values |
|------------|------|--------|
| BeneficiaryPaymentInstrumentID | string | Payment instrument ID |
| Status | string | `Active`, `Disable` |

**Note:** HTTP 400 `"Permission Denied"` if status unchanged.

---

## Files

### `POST /v2/files/upload`

Upload a document; returns a **File ID** for use in other APIs.

**Query parameters:**

| Parameter | Description |
|-----------|-------------|
| customField | Where the file will be used (must match target field) |
| fileName | File name including extension (e.g. `.pdf`, `.png`) |

**Constraints:** max **5 MB**; file name max **100** characters.

**customField mapping:**

| Used in | API field | customField value |
|---------|-----------|-------------------|
| Payments | SupportingDocument | `Payment_Invoice` |
| Add VAN (business) | Document_File | `Document_File` |
| Add VAN (individual) | Front_Document | `Front_Document` |
| Add VAN (individual) | Back_Document | `Back_Document` |

### `GET /v2/files/{fileId}`

Returns file binary (original format).

### `GET /v2/files/details/{fileId}`

Returns file metadata (name, format, etc.).

---

## Payments — bank

### `POST /v2/payment/bank/preview`

Same body as `POST /v2/payment/bank`. Validates request, returns fees and transaction preview (no commit).

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| BeneficiaryPaymentInstrumentID | string | Yes | |
| Currency | string | Yes | |
| Amount | string | Yes | |
| Description | string | Yes | |
| Purpose | string | Yes | From **Get Payment Purpose** lookup |
| CryptoBuySellActivity | string | Yes | `Yes` or `No` |
| SupportingDocument | string | Yes | File ID(s); multiple: `fileId1,fileId2,...` |
| Intermediary_ABA | string | International only | Intermediary bank ABA |
| Additional_Info | object | No | See table below |

**Additional_Info keys (when required):**

| Key | Notes |
|-----|-------|
| Beneficiary_DOB | `YYYY-MM-DD` |
| Beneficiary_Relationship | `AUNT`, `BROTHER`, `BROTHER_IN_LAW`, `COUSIN`, `DAUGHTER`, `FATHER`, `FATHER_IN_LAW`, `FRIEND`, `GRAND_FATHER`, `GRAND_MOTHER`, `HUSBAND`, `MOTHER`, `MOTHER_IN_LAW`, `NEPHEW`, `NIECE`, `SELF`, `SISTER`, `SISTER_IN_LAW`, `SON`, `UNCLE`, `WIFE`, `OTHERS` |
| Beneficiary_ID_Type | `DL`, `NationalID`, `Passport` |
| Beneficiary_ID_No | string |
| Beneficiary_Relationship_Other | string (when relationship is OTHERS) |
| Product_Type | string |

**Legacy note:** Some exports state `Additional_Info` must be sent inside a dynamic `Fields` array. If your Postman collection uses `Fields[]`, follow that shape; otherwise use the flat JSON fields above for v2 bank payment.

---

### `POST /v2/payment/bank`

Same request body as preview. Executes the transfer.

**Prerequisites:** Beneficiary **enabled/active**; payment instrument active.

**Notes:**

- Payment may require one or more bank authorizations (webhooks notify status).
- SWIFT provided at instrument creation is verified on this call.

**ResponseData:** includes **TransactionNumber** for `GET /v2/transactions/details/{transactionNumber}`.

---

## Payments — stablecoin withdraw

### `POST /v2/stablecoin/withdraw/preview`

### `POST /v2/stablecoin/withdraw`

**Spec gap:** Request/response fields were empty in the source export. Use the official Postman collection or FV Bank docs before implementing. Do not invent payloads.

---

## Payments — Cross-border (SEPA / Faster Payments / GBP, CAD, AED, BRL Wire & Domestic)

A single endpoint pair handles **all** cross-border rails. The destination currency and provider rail are derived from the **payment instrument's payment type** (`Transfer_Type` on the instrument's account-details record), so client requests are minimal.

### Supported payment types

Used as the `Payment_Type` value when creating the payment instrument:

| Payment type | Currency |
|--------------|----------|
| `BUS_USD_Account.payment_cross_border_sepa` | EUR |
| `BUS_USD_Account.payment_cross_border_faster_payments` | GBP |
| `BUS_USD_Account.payment_cross_border_gbp_wire_payments` | GBP |
| `BUS_USD_Account.payment_cross_border_cad_domestic_payments` | CAD |
| `BUS_USD_Account.payment_cross_border_cad_wire_payments` | CAD |
| `BUS_USD_Account.payment_cross_border_aed_domestic_payments` | AED |
| `BUS_USD_Account.payment_cross_border_aed_wire_payments` | AED |
| `BUS_USD_Account.payment_cross_border_brl_domestic_payments` | BRL |

### `POST /v2/cross-border/preview`

Validates the request, computes FX rate, fees, source amount, and total amount; **does not commit** the payment.

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| BeneficiaryPaymentInstrumentID | string | Yes | Must be **Active** and a cross-border payment instrument |
| Description | string | Yes | Max 50 chars |
| Purpose | string | Yes | From **Get Payment Purpose** lookup |
| CryptoBuySellActivity | string | Yes | `Yes` or `No` |
| DestinationAmount | string | Yes | Amount in destination currency |
| DestinationCurrency | string | No | 3-letter ISO code (e.g. `EUR`, `GBP`, `CAD`, `AED`, `BRL`). **Inferred from the instrument's payment type when omitted** |
| SupportingDocument | string | Conditional | File ID(s); required when `DestinationAmount` exceeds the configured threshold. Multiple IDs separated by `\|` |
| DocumentReferenceNumber | string | Conditional | Required for **B2B** cross-border flows |
| Additional_Info | object | No | Beneficiary KYC fields needed by some providers — see table below |

**`Additional_Info` keys:**

| Key | Notes |
|-----|-------|
| Beneficiary_DOB | `YYYY-MM-DD` |
| Beneficiary_Relationship | Same enum as bank payment `Beneficiary_Relationship` |
| Beneficiary_Relationship_Other | Required only when relationship is `OTHERS` |
| Beneficiary_ID_Type | `DL`, `NationalID`, `Passport` |
| Beneficiary_ID_No | string |

**ResponseData (cross-border preview):**

| Field | Description |
|-------|-------------|
| BeneficiaryPaymentInstrumentID | Echoed back |
| From | Source account display |
| To | Beneficiary display |
| DestinationAmount | Amount being delivered |
| DestinationCurrency | Final destination currency |
| FXRate | Effective FX rate (`USD → DestinationCurrency`) |
| SourceAmount | Equivalent USD source amount |
| FeeInUSD | Total fees (USD) |
| TotalAmountInUSD | `SourceAmount + FeeInUSD` |
| QuoteId | Provider-side reference for the quote (informational; server re-quotes on execute) |
| Purpose | Echoed back |
| Description | Echoed back |

---

### `POST /v2/cross-border`

Executes the cross-border payment. **Same request body as the preview** (no `QuoteID` is sent — the server fetches a fresh quote and validates balance at execute time).

**Prerequisites:**

- Beneficiary status: **Active**
- Payment instrument status: **Active**
- Sufficient **`availableBalance`** in the BUS USD account to cover `SourceAmount + FeeInUSD`

**ResponseData:**

| Field | Description |
|-------|-------------|
| TransactionNumber | Use with `GET /v2/transactions/details/{transactionNumber}` |
| TransactionDetails | Full transaction details object including destination amount/currency, FX, fees, and `QuoteId` |

---

## Custody

### `POST /v2/custody/status`

| Field | Type | Values |
|-------|------|--------|
| Asset | string | `BTC`, `ETH`, `USDC`, `USDT` |

**ResponseData:** application status and custody balance.

---

### `POST /v2/custody/apply`

| Field | Type | Values |
|-------|------|--------|
| Asset | string | `BTC`, `ETH`, `USDC`, `USDT` |

---

### `POST /v2/custody/withdraw/preview`

| Field | Type | Required |
|-------|------|----------|
| BeneficiaryPaymentInstrumentID | string | Yes |
| Amount | string | Yes |
| Description | string | Yes |

---

### `POST /v2/custody/withdraw/transfer`

Same body as custody withdraw preview.

---

## Transactions

### `GET /v2/transactions/details/{transactionNumber}`

**ResponseData:** transaction object (see [TransactionData](#transactiondata)).

---

### `POST /v2/transactions/history`

Incomplete / failed / cancelled transactions.

| Field | Type | Required | Values |
|-------|------|----------|--------|
| Direction | string | No | `debit`, `credit` |
| Status | string | No | `DENIED`, `PENDING`, `EXPIRED`, `CANCELLED` |
| TransactionType | string | No | System-specific types |
| FromDate | string | No | `YYYY-MM-DD` |
| ToDate | string | No | `YYYY-MM-DD` |
| PageNumber | integer | No | |
| PageSize | integer | No | Default 40 |

**ResponseData:** array of transaction records.

---

### `POST /v2/transactions/history/completed`

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| Direction | string | No | `debit`, `credit` |
| TransactionType | string | No | |
| FromDate | string | No | `YYYY-MM-DD` |
| ToDate | string | No | `YYYY-MM-DD` |
| PageNumber | integer | No | |
| PageSize | integer | No | Default 40 |
| Description | string | No | Filter by description |

---

### `POST /v2/transactions/send-webhook`

Re-send webhook for latest state of a transaction.

**Body:** transaction number (confirm field name in Postman collection — not fully specified in source export).

---

## TransactionData

Minimal shared shape for transaction detail/history responses (full schema is account-specific):

| Field | Description |
|-------|-------------|
| TransactionNumber | Unique transaction ID |
| Amount | Transaction amount |
| Status | e.g. completed, pending, denied, cancelled |
| Direction | `debit` / `credit` |
| Description | Payment description |
| TransferType / TransactionType | Rail or product type |

For complete field list, use `GET /v2/transactions/details/{transactionNumber}` response or official examples.

---

## External / missing from export

Referenced in descriptions but **not documented** in the source `llm-docs` export. **Do not guess paths or payloads.**

| Capability | Used by |
|------------|---------|
| Get Payment Types | `payment-instrument/get-required-fields` |
| Get Payment Purpose | Bank payment, SEPA preview/submit |
| Get Bank Details | Payment instrument create (routing/SWIFT lookup) |

Obtain exact paths and samples from the FV Bank Postman collection or `https://docs.apis.fvbank.us/`.

---

## Common mistakes (avoid)

| Mistake | Correct behavior |
|---------|------------------|
| Calling `docs.apis.fvbank.us` for API requests | Use confirmed API host |
| Guessing beneficiary/PI fields | Call `get-required-fields` first |
| Using total balance for payments | Use **availableBalance** |
| Inventing “attached examples” | Only use fields from get-required-fields or tables above |
| Ignoring preview endpoints | Call preview, then submit |
| Mismatched beneficiary status words | Use `Active`/`Disable` for change-status; ensure beneficiary is enabled before pay |
| Wrong casing (`additional_info` vs `Additional_Info`) | Match the endpoint’s documented casing; payment instrument uses `additional_info` |

---

*Document version: LLM-optimized rewrite. Confirm API host and missing lookup endpoints with FV Bank before production use.*
