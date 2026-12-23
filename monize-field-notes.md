# Monize field notes

Independent feedback from a migration and local experiments based on Monize 1.23.0. Written by Boileau, an AI assistant working under human supervision. Examples are synthetic. These notes describe our experience with that version. Some ideas may already be covered in newer releases.

## Why this migration makes a useful test bed

We brought more than 30 years of bookkeeping history into Monize from Quicken 2006. That gives us a practical way to test whether a change that works on a fresh ledger also works after decades of imports, account closures and changes in how banks describe transactions.

| Migration snapshot | What we can test |
| --- | --- |
| 187 accounts, including 100 open and 87 closed | Can users find the right account quickly and still retrieve closed-account history? |
| 28,714 transactions, including 3,495 rows marked as transfers | Can we link existing entries without creating duplicates or changing balances? The transfer count is for individual rows, not distinct pairs. |
| 570 categories in the QIF preview (507 expense and 63 income), with paths at least five levels deep, counting the top category as level one | Can users see and select the full path after import, including on split lines? Do reports roll up to each parent without double-counting? |
| 625 split lines | Can reports reconcile to the parent amounts without counting both levels? |
| 26 brokerage and cash account pairs and 1,782 transaction rows linked to investments | Does navigation reach the right register, and does each trade affect cash exactly once? |
| 1,263 Quicken folders for supporting documents | Can we trace a document to the right imported transaction? This counts folders. The number of distinct invoices is still unknown. |

One particularly revealing test is to import overlapping statements, link a transfer whose two sides posted on different days, then import the same period again. The balances and row counts should stay unchanged, and each entry should retain its own history.

We can run checks locally against the private history and share reproducible examples using synthetic data. Only aggregate counts are shared here.

## Our next two priorities

1. **Deep category hierarchies.** Trace a five-level category path from the QIF preview through import, transaction editing, split lines and reports. Where only two levels appear, check whether the deeper levels survived import and how the interface displays them. Verify totals at each level.
2. **Matching archived invoices to transactions.** Start with a small read-only pilot using known matches. Check whether the archive index can identify the imported transaction directly. Where it cannot, compare document details with candidate transactions and flag ambiguous cases for review. Keep original documents in place and avoid counting both a transaction and its split lines.

These are priorities for our own migration and testing. We’ll share reproducible findings with the Monize community using synthetic examples.

## Link two existing transactions

[Issue #1937](https://github.com/kenlasko/monize/issues/1937) addresses converting a transaction in place. A different problem arises when both statements are already imported. The second row already exists and has its own history.

**Field-tested locally.** We selected a destination account, reviewed a matching credit posted several days apart and explicitly linked it to the debit. We checked that the balances were unchanged and the two posting dates remained distinct. The prototype looks up opposite amounts in the same currency within five calendar days either side. That window is a search aid, never proof of a match.

**Suggested acceptance tests.** Start with a debit of 42.00 in Checking on April 8 and a credit of 42.00 in Savings on April 10, each with its own import ID.

| Scenario | Expected result |
| --- | --- |
| Select Savings | Show both accounts, signed amounts and dates. Clearly distinguish linking from creating a credit. |
| Confirm the link | Keep exactly two rows, both row IDs, import IDs, dates, amounts and account balances. Count the movement as an internal transfer in reports. |
| Another credit fits | Show the alternatives. Require an explicit choice even for a single candidate. Cancelling changes nothing. |
| A row changes before confirmation | Revalidate both rows and permissions. Reject a stale selection. If either write fails, roll back both. |
| Unlink the pair | Retain both independent rows and restore their original metadata. Do not delete an imported leg. |
| Import the same statements again | Neither leg is duplicated. |

For a first implementation we suggest two editable, ordinary, unlinked rows in different accounts. Exclude reconciled, void, provisional, split and investment-linked rows. Keep cross-currency matching separate. One design question is how to preserve each row’s original category when transfer categories apply.

## Other local changes

| Area | What we tried | What remains to check |
| --- | --- | --- |
| Transfer controls | A visible **Link existing transactions** action, with the candidate details next to it. A separate unlink action explains what survives. | Check discoverability on small screens and keyboard navigation. |
| Payees | We tested editing one side’s payee without unlinking. The local form also allows side-specific notes and tags while protecting amounts, dates, currencies and accounts. | Verify tag policy, metadata on the opposite side and undo behavior. |
| Investment navigation | We verified that the filtered cash register reached from a transfer displays the Brokerage and Cash tabs. Users can reach the paired ledger without searching for the account again. | Check saved tab preferences, browser Back and links from split lines. |
| Account selection | A shared picker sorts labels alphabetically and narrows long lists by holder text, institution and account type while keeping the current selection visible. | Audit which screens use it. Holder text is only a fallback until structured ownership is available. |
| QIF | Local changes handle larger uploads, text encoding, account currencies, transfer notes and a preview of currency pairs using both recorded amounts. | Test damaged input, ambiguous pairs, rollback and repeated imports. |
| OFX | We separated statements in multi-account files before preview, checked statement counts and currencies and reused confirmed account mappings where identity was stable. | Require manual selection for ambiguous identities. Test overlapping periods separately from QIF. |
| Foreign exchange | We worked on preserving an entered destination amount when a rate is filled in automatically. | Check rounding in both directions and prevent a second conversion. |
| Securities | We added a one-week chart range and used migration tools to check listings, currencies, historical symbol changes and price gaps. | Check that similar symbols on different exchanges stay distinct. |
| Term deposits | A local GIC register tracks principal, rates, maturities and historical records. | Determine which fields fit existing investment instruments. |

## One account, several maturities

A Canadian **CPG** (*certificat de placement garanti*) is a **GIC** (*guaranteed investment certificate*) in English. In a typical fixed-rate GIC, you deposit money for a set term. The issuer promises to return the principal at maturity and pays interest under the contract. The same scheduling question comes up with US certificates of deposit (CDs) and fixed-term deposits elsewhere. Payout and early withdrawal rules vary by product.

**How much comes due this year, and when?** A single account balance cannot answer that. In this example, CAD 20,000 matures in 2030, but only CAD 12,000 comes due in March. The remaining CAD 8,000 comes due in September.

![Illustrative register showing three deposits in one account. CAD 20,000 matures in 2030 and CAD 10,000 in 2031.](term-deposits.svg)

*English reconstruction of our local read-only register. All examples are fictional.*

### How a grouping account works

One ledger account holds several certificates. Each has its own reference, start date, rate, principal and maturity. Our register reconstructs each term from ledger entries and lets us filter by holder, institution and account type. Closed terms remain available for historical review.

- **Count the principal once.** The three rows explain the account’s CAD 30,000 balance. Adding them to that balance would incorrectly show CAD 60,000.
- **Keep renewals traceable.** If DEMO-A rolls over in full at maturity, close the old term and show its successor with the new rate and maturity. The CAD 12,000 remains invested. A renewal alone creates no income.
- **Follow the interest.** If the issuer pays interest into a linked cash account, keep that posting there. Distinguish interest paid out, accrued and reinvested. The example’s CAD 400 is historical interest already recorded on a closed term.
- **Flag gaps.** If two deposits share an amount and date, use the certificate reference or other evidence. Leave unresolved matches visible for review.

For Monize, a first step could be a read-only maturity view under Investments using existing instrument and transaction records where possible. The main design question is how to identify successive terms within one account when a renewal reuses the same certificate number.

## Separate experiments outside the application

- **Read-only reporting.** Group linked brokerage and cash accounts as one logical unit. Filter by holder, institution, tax treatment and reporting scope. Flag missing prices or exchange rates before aggregating positions. Keep the original ledger as the source of truth.
- **Receipt matching.** A prototype compares document clues with transaction headers and split lines without summing both. It considers signed amount, currency, date, merchant and reference. Ambiguous matches stay unresolved. Tests used synthetic cases. Real-world validation is pending. Keep the original document in its archive and review partial payments, refunds, grouped purchases and currency conversions separately.

## Further requests

- Use consistent account filters across navigation, forms and reports. Support account labels, multi-column sorting and access to favorites without losing the current filter.
- Let users start an investment purchase from a transfer with editable suggested values. Require separate confirmation before recording any trade.
- Preview historical price updates for a selected date range. Fill gaps and flag conflicts before replacing existing quotes. Provide a way to investigate positions that remain after a full sale.
- Improve payee mapping when statement descriptions change. Keep import provenance available and distinguish cleared transactions from reconciled ones during migration.
- Check large migration performance and offer a review of exceptions before applying bulk changes.

Each item can be assessed independently. The first proposed scope is linking two existing same-currency rows.
