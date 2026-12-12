# Solana Ops Kit

Free, open-source n8n workflow templates for running everyday Solana operations without writing code.

Every template only reads public chain data. None of them hold private keys or move funds.

## Templates

| Template | What it does | Status |
| --- | --- | --- |
| [Wallet Ledger](workflows/solana-wallet-ledger.json) | Logs every SOL and USDC movement on a wallet to a Google Sheet, with the fiat value at run time, for bookkeeping | v0.1 |
| [Wallet Activity Alerts](workflows/solana-wallet-alerts.json) | Watches one or more wallets and sends each incoming or outgoing SOL and USDC transfer to Telegram | v0.1 |
| [Solana Pay Reconciliation](workflows/solana-pay-reconciliation.json) | Creates Solana Pay invoice links from a form, then marks each invoice paid in a Google Sheet when the matching USDC payment lands | v0.2 |
| Payout Log CSV | Monthly CSV export of outgoing payments for accounting | Planned |
| Approval Watch | Alerts when a new token delegate approval appears on a wallet | Planned |

All three templates were tested against Solana mainnet on a self-hosted n8n instance before release. Solana Pay Reconciliation v0.2 was also tested with a real phone wallet payment, which is how the missing-reference case was found.

## Before you start

- **RPC endpoint.** Every template defaults to `https://api.mainnet-beta.solana.com`. It works for light use but is rate limited. For anything regular, put a free key from an RPC provider into the settings node.
- **Import.** In n8n, go to **Workflows > Import from File** and pick the JSON file.

## Wallet Ledger: setup

1. Import `workflows/solana-wallet-ledger.json`.
2. Open the **Config** node and set:
   - `wallet`: the Solana address to watch
   - `label`: a name for the wallet
   - `rpcUrl`: your RPC endpoint
   - `fiat`: the currency for the value column, for example `cad`, `usd` or `eur`
3. Create a Google Sheet with a tab named `Ledger`, paste its URL into **Append to Google Sheet**, and connect your Google credential.
4. Run it once manually, then activate it. It checks every 30 minutes.

Columns written: `date_utc`, `wallet_label`, `direction`, `sol_change`, `usdc_change`, `network_fee_sol`, `value_<fiat>`, `price_source`, `signature`, `explorer`

## Wallet Activity Alerts: setup

1. Import `workflows/solana-wallet-alerts.json`.
2. Open the **Config** node. Add one line per wallet to the `wallets` list, each with an address and a label.
3. Optional settings in the same node:
   - `minSol` and `minUsdc`: moves smaller than these are ignored (default 0.001 SOL and 0.01 USDC, which hides fees and dust)
   - `lookback`: how many recent transactions are checked per wallet per run (default 15)
   - `alertOnFirstRun`: leave `false` so the first run only records history instead of flooding you
4. Open **Send Telegram Alert**, connect your Telegram bot credential and set the chat ID. To use Slack or email instead, replace that node and map `{{ $json.message }}`.
5. Activate the workflow. It checks every 5 minutes.

Each alert shows the direction (IN, OUT or SWAP), the amounts, the counterparty when one can be identified, the network fee if the wallet paid it, the time and a Solscan link.

## Solana Pay Reconciliation: setup

The workflow has two parts in one file: a form that creates invoices, and a watcher that marks them paid.

1. Import `workflows/solana-pay-reconciliation.json`.
2. Create a Google Sheet with a tab named `Invoices` and this header row:
   `invoice_id`, `created_utc`, `customer`, `description`, `amount_usdc`, `recipient`, `reference`, `pay_url`, `status`, `paid_utc`, `paid_signature`, `payer`, `received_usdc`, `match_method`
3. Paste the sheet URL into **Save Invoice**, **Get Pending Invoices** and **Mark Invoice Paid**, and connect your Google credential on all three.
4. Open **Invoice Settings** and set `recipient` to the public address that receives USDC, and `merchantLabel` to your business name.
5. Activate the workflow. Open the form URL shown on **New Invoice Form**, enter a description and an amount, and submit.
6. The form shows a `solana:` payment link. Send it to the customer, or turn it into a QR code. Any Solana Pay compatible wallet can pay it.
7. Every 2 minutes the watcher looks up each pending invoice's reference key on chain. When it finds the payment, it checks that the recipient's USDC balance rose and sets `status` to `paid` (or `underpaid` if less arrived), with the time, signature and payer.

How it works: each invoice gets a random reference key that is added to the payment link. Solana Pay wallets include that key in the payment transaction, which lets the watcher find the payment without scanning your whole wallet history.

Backup match: some wallet apps pay the right address and amount but drop the reference key. When no payment carries the key, the watcher looks at USDC transfers into the recipient's account made after the invoice was created, and accepts one only if the amount matches exactly. The `match_method` column shows `reference` or `amount`. If you issue several invoices for the same amount at the same time, an amount match cannot tell them apart, so vary the amounts by a cent or ask payers to use a wallet that keeps the reference.

Security note: the form is public to anyone with its URL. To restrict it, turn on authentication in **New Invoice Form**.

## Notes

- **Fiat values are a convenience, not tax advice.** The Ledger uses the CoinGecko spot price when the workflow runs, not the exact price at the moment of the transaction. Check day-of prices before filing.
- **Memory.** The Ledger and Alerts templates remember what they have already processed in the workflow's static data. n8n only saves that data on runs of an active workflow, not on manual test runs.
- **Scope of v0.1:** native SOL and USDC only. Other SPL tokens are ignored.
- **Underpaid invoices** stay on the watch list. If another payment carrying the same reference key arrives, the amounts are added up and the invoice switches to `paid`.

## License

MIT
