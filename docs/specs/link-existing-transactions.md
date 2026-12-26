# Linking and unlinking existing transactions

Draft for [Monize #3228](https://github.com/kenlasko/monize/issues/3228), pending maintainer approval. This extends the transaction form alongside the existing conversion actions.

## 1. Invariants

- Link and Unlink update two rows in place. Keep each ID, import identity, account, signed amount, currency, posting date, payee, description, reference, status, tags and attachments. No balance change, including when dates straddle a reporting boundary (INV-BALANCE-001).
- Follow the share transfer pattern in `transfer-pair-link.service.ts`. Within one scoped database transaction, lock both rows in stable ID order, recheck ownership, the snapshot shown to the user (both IDs, dates, signed amounts, currencies, accounts, statuses, categories, links and update timestamps), account eligibility, row shape and category eligibility, then write both or roll back. Invalidate both accounts’ caches after commit (INV-CACHE-001). No trigger, schema change or origin marker.
- A linked pair has reciprocal links and at most one shared category (INV-CATEGORY-002). Only eligible rows may hold a Transfer category (INV-CATEGORY-001). Reports exclude both legs from income and expenses while linked (INV-REPORT-003). Keep the existing paired VOID rules (INV-TRANSFER-001).

## 2. Decisions

| Action | Condition | Result |
| --- | --- | --- |
| Suggest | Ordinary unlinked entries in two different accounts owned by the user, same currency, exact opposite nonzero amounts | Show candidates with account, date, amount and payee. Search within five calendar days either side of the opened row. Return at most 20 eligible matches, ordered by absolute date difference, date, then ID. Never preselect, even with one match. |
| Link | User explicitly chooses a row and confirms one transfer category or none | Show which categories will be replaced. Set both links and apply the choice to both rows. Leave creation of a new counterpart as a separate action. |
| Edit | User saves a linked transfer | Use the server-side rules below for every client. |
| Unlink | Any ordinary editable reciprocal two-row transfer between owned accounts, regardless of origin | Clear both links, transfer flags, transfer-only fields and any Transfer category. Retain Income and Expense categories. Keep both transactions. Do not reconstruct previous categories. |
| Convert to transaction | Existing conversion selected | Keep the separate conversion action and explicitly warn that it removes the other leg. |

## 3. Example

Checking has −42.00 on April 30 and Savings has +42.00 on May 2. Linking keeps both dates and leaves April’s closing balances unchanged. Editing just the description does not synchronize the dates. Unlinking leaves both original amounts and dates in their respective registers.

## 4. Missing data and refusals

Cancel or no selection means no write. Never infer missing amounts, currency or ownership. Exclude split, shared-expense-linked, investment-linked, provisional, void and reconciled rows from Link. Respect edit locks for Unlink. Reject missing, changed, inaccessible or incompatible rows and invalid category choices before writing. Refresh candidates after a conflict.

## 5. Editing a pair

In `updateTransfer`, identify the opened row by ID, even when it is the incoming leg. Compare supplied values with that row on the server for the form, assistant and MCP. Ignore omitted and unchanged fields. Saving the May 2 row unchanged must leave April 30 intact.

- For each changed date, payee, description, reference or tag set, compare the two stored values before editing. If equal, apply the edit to both legs. If different, change only the opened row. Compare tags as sets.
- Apply amount and category changes to both legs under the existing transfer rules. Keep opposite signs. A status edit affects only the opened row except transitions into or out of VOID, which apply to both.
- Compute each account’s balance delta separately as its leg’s new contribution minus its old contribution. Evaluate the leg’s own date and status in each state. A future or void leg contributes zero. Do not use the outgoing date to decide both balances.

## 6. Undo

In this version, refuse history Undo of Link without writing either row. Show “Use Unlink to keep both transactions.” Never direct the user to conversion, which deletes the other leg.

## 7. Test matrix

- Form tests cover zero, one and multiple candidates, explicit confirmation, cancellation, category replacement and the distinction between Unlink and conversion.
- Database tests cover both directions, concurrent attempts, rollback on second-write failure, ownership and lock refusals, unchanged balances, category and report behavior, and Unlink on both existing and newly linked transfers.
- Edit one field with different dates, payees, descriptions, references and statuses on the two legs. Check every untouched value on both sides.
- Import two statements with distinct stable import IDs, link the entries, then re-import both statements. Expect zero inserts, unchanged IDs, links and balances.

- Open the later leg and submit a full unchanged payload from each client. Check both dates. Exercise equal and unequal stored values for every editable descriptive field in both directions, including reordered tags. Check shared amount and category changes, local status changes and paired void/unvoid.
- With today set to May 1, change the April 30 debit and May 2 credit from 42 to 50. Only checking changes by −8. Void the pair and check that only checking increases by 50. Unvoid it, then move only the incoming date to today. Savings increases by 50 exactly once.
- Include two equal same-day deposits in different eligible accounts. Require explicit selection, preserve the unchosen row and reject stale snapshots. Check the ±5-day boundaries, the 20-row cap, stable ties and shared-expense exclusion.
- Unlink pairs with Transfer, Income, Expense and absent categories. Only Transfer clears. Verify the Undo message and preservation of both import IDs.
