# Standard Reserve — Monetary Policy Simulator

An interactive, educational web application that visualizes **The Standard Reserve's** autonomous on-chain central bank monetary policy.

> **Community-built tool** — designed to help bankers and newcomers understand how $STANDARD's expansion/contraction mechanism works.

![Standard Reserve Simulator](https://img.shields.io/badge/Standard_Reserve-Simulator-gold?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-Single_File-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

## 🎯 Features

### 🎛️ Interactive Monetary Policy Simulator
- **ETH Flow Slider** — Simulate capital inflows and outflows
- **Real-time state transitions** — Watch the protocol switch between Expansion, Contraction, and Neutral
- **Live metrics** — Token supply, issuance rate, vault balances, burn counter
- **Adjustable parameters** — Branch count, epoch duration, simulation speed

### 📊 Visual Dashboard
- **Capital Flow Visualization** — Animated node graph showing ETH flowing through the protocol
- **Token Supply Chart** — Real-time line chart tracking supply and burns over time
- **Animated particles** — Flowing dots showing capital movement between protocol components

### 📖 Educational Walkthrough
- Step-by-step explanation of how The Standard Reserve works
- Expansion vs Contraction phase comparison
- Charter and Branch economics explained

### 🏦 Charter ROI Calculator
- Estimate returns across Bull / Base / Bear scenarios
- Adjustable branch count, volume, and price parameters
- Branch cost (burn) visualization

## 🚀 Quick Start

### Option 1: Just Open It
```bash
# Clone this repo
git clone https://github.com/GPOLNFT/standard-reserve-simulator.git

# Open index.html in your browser
start index.html  # Windows
open index.html   # macOS
```

### Option 2: GitHub Pages (Recommended)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Select **Deploy from a branch → main → / (root)**
4. Your simulator is live at `https://GPOLNFT.github.io/standard-reserve-simulator/`

### Option 3: Vercel / Netlify
Just drag and drop the folder — it's a single static file.

## 🏗️ Tech Stack

- **Zero dependencies** — Pure HTML, CSS, JavaScript
- **Single file** — Everything in one `index.html`
- **Canvas API** — For charts and flow visualizations
- **CSS Variables** — Easy theming
- **Responsive** — Works on mobile and desktop

## 📐 Architecture

The simulator uses a simplified model of Standard Reserve's monetary policy:

| Parameter | Expansion (ETH Inflow) | Contraction (ETH Outflow) |
|-----------|----------------------|--------------------------|
| Issuance | ↑ Accelerated minting | ↓ Halted |
| Vaults | 70% → Expansion Vault | Revenue → Contraction Vault |
| Burns | Branch operation burns | Buyback & burn |
| Reserves | Accumulates gold/POL | Sells to support price |

## ⚠️ Disclaimer

This is an **educational tool** built by the community. It uses simplified models and should not be used for financial decisions. Not affiliated with The Standard Reserve team.

## 🔗 Links

- [@standard_rsv](https://x.com/standard_rsv) — Official project account
- [standardreserve.xyz](https://www.standardreserve.xyz/) — Official website

## 📄 License

MIT — Feel free to fork, modify, and share.

---

*Built with ♥ for the Standard Reserve community*
