# Linking and unlinking existing transactions

Draft for [Monize #3228](https://github.com/kenlasko/monize/issues/3228), pending maintainer approval. This extends the transaction form alongside the existing conversion actions.

## 1. Invariants

- Link and Unlink update two rows in place. Keep each ID, import identity, account, signed amount, currency, posting date, payee, description, reference, status, tags and attachments. No balance change, including when dates straddle a reporting boundary (INV-BALANCE-001).
- Follow the share transfer pattern in `transfer-pair-link.service.ts`. Within one scoped database transaction, lock both rows in stable ID order, recheck ownership, versions, account eligibility, row shape and category eligibility, then write both or roll back. Invalidate both accounts’ caches after commit (INV-CACHE-001). No trigger, schema change or origin marker.
- A linked pair has reciprocal links and one shared transfer category or none (INV-CATEGORY-001). Reports exclude both legs from income and expenses while linked (INV-REPORT-003). Keep the existing paired VOID rules (INV-TRANSFER-001).

## 2. Decisions

| Action | Condition | Result |
| --- | --- | --- |
| Suggest | Ordinary unlinked entries in two different accounts owned by the user, same currency, exact opposite nonzero amounts | Show candidates with account, date, amount and payee. Rank by date proximity. Never preselect, even with one match. |
| Link | User explicitly chooses a row and confirms one transfer category or none | Show which categories will be replaced. Set both links and apply the choice to both rows. Leave creation of a new counterpart as a separate action. |
| Edit | User saves a linked transfer | Send and apply only changed fields. Preserve untouched per-leg values, including dates and statuses. Keep shared category and paired amount rules. |
| Unlink | Any ordinary editable reciprocal two-row transfer between owned accounts, regardless of origin | Clear both links, transfer flags, transfer-only fields and categories. Keep both rows as uncategorized transactions. No restoration of prior categories. |
| Convert to transaction | Existing conversion selected | Keep the separate conversion action and explicitly warn that it removes the other leg. |

## 3. Example

Checking has −42.00 on April 30 and Savings has +42.00 on May 2. Linking keeps both dates and leaves April’s closing balances unchanged. Editing just the description does not synchronize the dates. Unlinking leaves both original amounts and dates in their respective registers.

## 4. Missing data and refusals

Cancel or no selection means no write. Never infer missing amounts, currency or ownership. Exclude split, investment-linked, provisional, void and reconciled rows from Link. Respect edit locks for Unlink. Reject missing, changed, inaccessible or incompatible rows and invalid category choices before writing. Refresh candidates after a conflict.

## 5. Test matrix

- Form tests cover zero, one and multiple candidates, explicit confirmation, cancellation, category replacement and the distinction between Unlink and conversion.
- Database tests cover both directions, concurrent attempts, rollback on second-write failure, ownership and lock refusals, unchanged balances, category and report behavior, and Unlink on both existing and newly linked transfers.
- Edit one field with different dates, payees, descriptions, references and statuses on the two legs. Check every untouched value on both sides.
- Import two statements with distinct stable import IDs, link the entries, then re-import both statements. Expect zero inserts, unchanged IDs, links and balances.
