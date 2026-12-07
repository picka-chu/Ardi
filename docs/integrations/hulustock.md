# Hulustock integration architecture

## Status

Implementation contract for the Ardi ↔ Hulustock integration. This document does not enable the integration or change any existing business.

## Product and inventory ownership

- A business remains in Ardi standalone mode unless its owner explicitly connects a Hulustock organization and branch.
- In connected mode, Hulustock is authoritative for product identity, price, availability, and inventory.
- Ardi's existing product rows are retained as a dormant backup. They are not synchronized by background jobs and must not be used to decrement stock while connected.
- Disconnect is an explicit owner action. It must require a stock/catalog review before standalone mode is re-enabled; stale Ardi quantities must never be restored automatically.

## Connection and authorization

- A connection is scoped to one Ardi business, one Hulustock organization, and one Hulustock branch.
- Use a dedicated, revocable integration credential scoped to that organization and branch. Do not store a user's password, a Supabase service-role key, or a global credential that can access arbitrary organizations.
- Store credentials encrypted at rest using the configured Ardi master encryption key. Fail closed when encryption is unavailable; never silently store plaintext credentials.
- Connection setup must prove the owner has manager/admin authority over the selected Hulustock organization and branch.
- Tokens and authorization headers must never be logged or returned to the Mini App.

## Catalog onboarding

The owner chooses one explicit path:
1. Import Ardi products into Hulustock.
2. Use the existing Hulustock catalog.
3. Connect without importing; keep the Ardi catalog dormant as a backup.

Import is preview-first. Show exact matches and possible duplicates separately. Never merge by product name alone. The owner must choose link-existing, create-new, or skip for ambiguous matches. Opening quantities must be recorded through Hulustock's stock-receiving/adjustment workflow so batch and stock-movement ledgers remain consistent. Persist a stable Ardi-product-ID → Hulustock-item-ID mapping.

## Order and inventory consistency

- Only newly confirmed, eligible Ardi orders are sent to Hulustock.
- Send one sale using a stable idempotency key derived from the Ardi order ID and business ID. Retries must return the original Hulustock sale rather than create another sale.
- Hulustock alone performs inventory deduction in connected mode. Ardi's local stock-sale routine must be bypassed only after the connection is verified active.
- If Hulustock is unavailable, preserve the order as pending synchronization, surface a clear owner-visible state, and retry safely. Do not mark it synchronized or silently fall back to local stock deduction.
- Store the remote sale ID and sync status for audit and support.

## Rollout and acceptance criteria

1. Add scoped Hulustock integration credentials and read-only catalog/branch validation.
2. Add Ardi connection persistence, encrypted secrets, and owner-only connect/disconnect controls.
3. Add import preview, explicit product mapping, and ledger-based opening-stock import.
4. Add idempotent sale creation and a retryable synchronization state machine.
5. Add reconciliation, disconnect safeguards, tests, and operational alerts.

No production business is switched by deployment. Activation is per-business, owner-initiated, and gated on successful catalog mapping and a verified test request.
