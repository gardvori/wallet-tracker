# Solana Wallet Tracker

Single-page web app untuk track wallet Solana — lihat balance, token holdings, dan transaction history.

## Demo

Buka langsung di browser:
```
https://gardvori.github.io/wallet-tracker/
```

## Features

- 🔍 **Track any wallet** — masukkan address, langsung lihat semua data
- 💰 **SOL balance** — real-time balance + USD value
- 🪙 **Token holdings** — semua token di wallet dengan symbol dari Jupiter
- 📜 **Transaction history** — 20 transaksi terakhir
- 🔄 **Refresh** — update data tanpa reload
- 📱 **Responsive** — jalan di desktop dan mobile
- 🔒 **Private** — tidak simpan data wallet kamu

## Tech

- Pure HTML/CSS/JS — no build tools, no dependencies
- Helius RPC untuk on-chain data
- Jupiter Token List untuk token metadata
- CoinGecko API untuk SOL price

## Usage

1. Buka `index.html` di browser
2. Paste Solana wallet address
3. Klik "Track"

Atau host sendiri:
```bash
# Python
python3 -m http.server 8080

# Node.js
npx serve .
```

## Monetisasi

- GitHub Sponsors di repo ini
- Tambah fitur premium: alert, multi-wallet, export CSV
- Bisa di-embed sebagai widget di website lain

## License

MIT
