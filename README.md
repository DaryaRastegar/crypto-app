# Crypto Tracker

A React app that lists cryptocurrency coins with their current prices, and shows a line chart of the price detail for a selected coin.

**Live demo:** https://daryarastegar.github.io/crypto-app/ (live prices from the CoinGecko API).

Deployed to GitHub Pages by a GitHub Actions workflow (`.github/workflows/deploy.yml`) on every push to `main`.

## Features

- List of coins with their current price
- Line chart showing the price detail for a selected coin
- Loading indicators while data is being fetched

## Built with

- React 18
- Vite 4
- Recharts for the price chart
- react-loader-spinner for loading states

## Running locally

```bash
npm install
npm run dev
```

Vite serves the app on http://localhost:5173 by default.

## About

Built by Darya Rastegar while learning React. More of my work: https://github.com/DaryaRastegar
