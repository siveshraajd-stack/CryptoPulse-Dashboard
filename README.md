# CryptoPulse - Real-Time Crypto Price Tracker

A production-ready web application for tracking real-time cryptocurrency prices using React, Vite, Tailwind CSS, and Chart.js. Consumes Binance's REST and WebSocket APIs.

## Features

- **Real-Time Updates**: Live price streaming via Binance WebSockets without page refresh.
- **Interactive Charts**: Historical price charts (1H, 4H, 1D, 1W timeframes) using Chart.js.
- **Responsive Design**: Mobile-friendly layout with a sidebar/grid system.
- **Dark/Light Mode**: Full theme support with automatic system preference detection.
- **Search & Filter**: Instantly search through tracked popular coins.
- **Performance Optimized**: Debounced renders, memoized charts, and efficient state mapping.

## Tech Stack

- **Framework**: React 18 (with Hooks) + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS 3
- **Icons**: Lucide React
- **Charts**: Chart.js + react-chartjs-2
- **Data APIs**: Binance REST API + Binance `!miniTicker@arr` WebSocket

## Folder Structure

```text
crypto-tracker/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable presentation components
│   │   ├── CryptoList.tsx  # Sidebar list with search
│   │   ├── CryptoDetail.tsx# Main stats for selected coin
│   │   ├── PriceChart.tsx  # Interactive K-Line chart
│   │   └── Layout.tsx      # Main layout wrapper & Navbar
│   ├── context/
│   │   └── ThemeContext.tsx# Dark/Light mode provider
│   ├── hooks/
│   │   ├── useCryptoData.ts# Merges WS and REST data points
│   │   └── useChartData.ts # Fetches historical chart lines
│   ├── lib/
│   │   └── utils.ts        # Tailwind class merging utility
│   ├── services/
│   │   ├── api.ts          # Binance REST API calls
│   │   └── websocket.ts    # Binance WebSocket manager
│   ├── App.tsx             # Root dashboard integration
│   ├── main.tsx            # React application entry point
│   └── index.css           # Global Tailwind base styles
├── index.html              # HTML entry template
├── tailwind.config.js      # Tailwind configurations
├── tsconfig.json           # TypeScript rules
├── package.json            # Project dependencies
└── README.md               # Documentation
```

## Setup Instructions

1. **Prerequisites**
   Ensure you have [Node.js](https://nodejs.org/) installed (v18 or higher recommended).

2. **Installation**
   Navigate to the project directory and install dependencies:
   ```bash
   npm install
   ```

3. **Running Locally**
   Start the Vite development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

4. **Production Build**
   To create an optimized production build:
   ```bash
   npm run build
   ```
   The generated output will be in the `dist` directory.
