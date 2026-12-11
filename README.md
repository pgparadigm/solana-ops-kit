# Solana Ops Kit

Free, open-source n8n workflow templates for running everyday Solana operations without writing code.

Every template only reads public chain data. None of them hold private keys or move funds.

## Templates

| Template | What it does | Status |
| --- | --- | --- |
| [Wallet Ledger](workflows/solana-wallet-ledger.json) | Logs every SOL and USDC movement on a wallet to a Google Sheet, with the fiat value at run time, for bookkeeping | v0.1 |
| Solana Pay Reconciliation | Matches incoming USDC payments to invoice references and marks invoices paid | Planned |
| Payout Log CSV | Monthly CSV export of outgoing payments for accounting | Planned |
| Approval Watch | Alerts when a new token delegate approval appears on a wallet | Planned |

## Wallet Ledger: setup

1. In n8n, go to **Workflows > Import from File** and pick `workflows/solana-wallet-ledger.json`.
2. Open the **Config** node and set:
   - `wallet`: the Solana address to watch
   - `label`: a name for the wallet
   - `rpcUrl`: your RPC endpoint (the public endpoint is rate limited; a free provider key is recommended)
   - `fiat`: the currency for the value column, for example `cad`, `usd` or `eur`
3. Create a Google Sheet with a tab named `Ledger`, paste its URL into **Append to Google Sheet**, and connect your Google credential.
4. Run it once manually, then activate it. It checks every 30 minutes.

## Columns written

`date_utc`, `wallet_label`, `direction`, `sol_change`, `usdc_change`, `network_fee_sol`, `value_<fiat>`, `price_source`, `signature`, `explorer`

## Notes

- **Fiat values are a convenience, not tax advice.** The value is the CoinGecko spot price when the workflow runs, not the exact price at the moment of the transaction. Check day-of prices before filing.
- **First run:** the workflow logs up to the last 25 transactions, then only new ones. It remembers what it has logged in the workflow's own static data.
- **Scope of v0.1:** native SOL and USDC only. Other SPL tokens are ignored.

## License

MIT
