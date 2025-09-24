# Binance Futures Testnet Bot (USDT-M) - Akarshana

## What this project contains
- `src/` : source code for CLI and bot utilities
  - `market_orders.py` : CLI to place MARKET orders
  - `limit_orders.py` : CLI to place LIMIT orders
  - `advanced/` : simple advanced strategies (TWAP, Stop-LIMIT example)
  - `utils.py` : `BasicBot` class and helpers
- `bot.log` : runtime logs (generated when you run the CLI)
- `report.pdf` : brief report (placeholder)
- `README.md` : this file

## Dependencies
Recommended Python packages (install into a virtualenv):
```bash
python -m venv venv
source venv/bin/activate  # (on Windows: venv\Scripts\activate)
pip install --upgrade pip
pip install binance-connector python-dotenv requests
```
- `binance-connector` or `binance-futures-connector` (client libraries for Binance Futures)
- `python-dotenv` for reading `.env` secrets during local testing
- `requests` (used for public endpoints/exchangeInfo)

## Testnet setup (quick)
1. Register at the Binance Futures Testnet: https://testnet.binancefuture.com. Create an account and obtain **API Key** and **Secret Key** from the `API Keys` area. (Do **not** use mainnet keys here.)
2. Store keys in a `.env` file at project root with:
   ```text
   BINANCE_API_KEY=your_testnet_api_key
   BINANCE_API_SECRET=your_testnet_secret
   ```

## Examples
- Place a market order:
  ```bash
  python src/market_orders.py BTCUSDT BUY 0.001 --api-key YOUR_KEY --api-secret YOUR_SECRET
  ```
  Or using `.env`:
  ```bash
  python src/market_orders.py BTCUSDT SELL 0.01
  ```

- Place a limit order:
  ```bash
  python src/limit_orders.py BTCUSDT BUY 0.001 41000 --timeInForce GTC
  ```

## Notes on design & safety
- All orders in this project target the Binance Futures **Testnet** base URL: `https://testnet.binancefuture.com`. This is configured by default in the code.
- The `BasicBot` class prefers the modern UMFutures connector (if `binance-connector` or `binance-futures-connector` is installed). If not present, the code will warn and fail fast for places that require signed requests (private endpoints).
- Logging: runtime logs are written to `bot.log` with timestamps and stack traces.
- **Important:** Always use Testnet keys when experimenting. Do NOT run this code with Mainnet API keys unless you understand the financial risk.

## References
- Binance Futures API docs (USDT-M): https://developers.binance.com/docs/derivatives/usds-margined-futures/trade/rest-api
- Futures Testnet: https://testnet.binancefuture.com
# Akarshana_binance_bot_project
