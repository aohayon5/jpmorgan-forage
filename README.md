# JPMorgan Chase Software Engineering Virtual Experience

Full-stack financial data processing and visualization platform completed through JPMorgan Chase's Software Engineering Virtual Experience on Forage. Built a complete pipeline from backend data streaming to real-time frontend visualization with trading signal detection.

## Overview

Three progressive tasks demonstrating full-stack financial technology development:
- **Backend**: Python HTTP server with real-time market data simulation
- **Frontend**: React/TypeScript application with live data visualization
- **Data Processing**: Real-time financial metrics calculation and trading signal detection
- **Technologies**: Python, React, TypeScript, JavaScript, HTML, CSS, Node.js, REST APIs

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  Task 1: Python Backend - Market Data Server                │
│  • Generates realistic stock price data (ABC, DEF stocks)   │
│  • Multithreaded HTTP server on port 8080                   │
│  • REST API endpoint: /query                                │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ HTTP Requests (100ms intervals)
                 ▼
┌─────────────────────────────────────────────────────────────┐
│  Task 2: React Frontend - Data Streaming Dashboard          │
│  • Fetches real-time bid/ask prices via REST API            │
│  • JPMorgan Perspective library for visualization           │
│  • Continuous data updates every 100ms                      │
└────────────────┬────────────────────────────────────────────┘
                 │
                 │ Enhanced with
                 ▼
┌─────────────────────────────────────────────────────────────┐
│  Task 3: Trading Signal Detection                           │
│  • Calculates price ratios between stocks                   │
│  • Detects trading opportunities (±5% deviation)            │
│  • Visual alerts when ratio crosses thresholds              │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

```
jpmorgan-forage/
├── forage-jpmc-swe-task-1/    # Python backend server
│   ├── server3.py             # Market data HTTP server
│   ├── client3.py             # Client for data consumption
│   └── test.csv               # Historical market data
│
├── forage-jpmc-swe-task-2/    # React dashboard
│   ├── src/
│   │   ├── App.tsx            # Main application component
│   │   ├── Graph.tsx          # Perspective chart component
│   │   └── DataStreamer.ts   # API client
│   └── public/
│       └── index.html         # Perspective library integration
│
└── forage-jpmc-swe-task-3/    # Trading signal detection
    ├── src/
    │   ├── App.tsx            # Enhanced streaming application
    │   ├── Graph.tsx          # Multi-metric visualization
    │   └── DataManipulator.ts # Price ratio calculations & alerts
    └── datafeed/
        └── server3.py         # Backend data server
```

## Task Details

### Task 1: Python Market Data Server & Client

**Objective:** Build a Python client to interface with a stock price data feed server

**Technologies:** Python, HTTP, REST API, JSON

**Implementation:**
- **Server (`server3.py`)**: Multithreaded HTTP server generating realistic market data
  - Simulates bid/ask prices for ABC and DEF stocks
  - Bounded random walk algorithm for realistic price movements
  - REST endpoint returns JSON with top bid/ask prices and sizes
- **Client (`client3.py`)**: Processes real-time market data stream
  - Fetches data every iteration (500 requests)
  - Calculates mid-price: `(bid_price + ask_price) / 2`
  - Computes price ratio between two stocks for correlation analysis
  - Handles edge cases (division by zero)

**Key Functions:**
- `getDataPoint()`: Extracts bid, ask, and calculates mid-price
- `getRatio()`: Computes ratio between two stock prices with zero-division handling

**Setup:**
```bash
cd forage-jpmc-swe-task-1
pip install -r requirements.txt
python server3.py  # Terminal 1
python client3.py  # Terminal 2
```

---

### Task 2: React Dashboard with Real-Time Streaming

**Objective:** Build interactive financial dashboard using React and JPMorgan's Perspective library

**Technologies:** React, TypeScript, JavaScript, HTML, CSS, Perspective, REST API

**Implementation:**
- **Continuous Data Streaming**: Fetches server data every 100ms using `setInterval`
- **State Management**: React state stores and updates server responses
- **Perspective Integration**: JPMorgan's data visualization library
  - Y-line chart displaying stock prices over time
  - Column pivots by stock symbol (ABC vs DEF)
  - Real-time chart updates on each data fetch

**Key Components:**
- **App.tsx**: Main component managing data fetching and streaming control
  - `getDataFromServer()`: Initiates 100ms interval for continuous updates
  - Streams 1000+ data points before stopping
- **Graph.tsx**: Perspective viewer wrapper
  - Configures chart type, aggregations, and columns
  - Updates table on each new data batch
- **DataStreamer.ts**: REST API client making XMLHttpRequest calls

**Setup:**
```bash
cd forage-jpmc-swe-task-2
npm install
npm start  # Frontend on port 3000
# Ensure server3.py running on port 8080
```

---

### Task 3: Trading Signal Detection System

**Objective:** Implement algorithmic trading signal detection based on price correlation

**Technologies:** React, TypeScript, Financial Mathematics, Real-time Analytics

**Implementation:**
- **Price Ratio Calculation**: Monitors `ABC/DEF` stock price ratio continuously
- **Trading Signal Logic**:
  - Upper bound: 1.05 (5% above parity)
  - Lower bound: 0.95 (5% below parity)  
  - Triggers visual alert when ratio crosses thresholds
- **Enhanced Visualization**:
  - Displays ratio, upper/lower bounds, and trigger alerts simultaneously
  - Historical ratio tracking for pattern identification

**Key Features:**
- **DataManipulator.ts**: Core trading logic
  - `generateRow()`: Calculates mid-prices for both stocks
  - Computes real-time price ratio
  - Determines if ratio exceeds bounds (potential trading opportunity)
  - Returns `trigger_alert` only when thresholds crossed
- **Graph.tsx**: Multi-metric chart configuration
  - Plots 4 series: ratio, upper_bound, lower_bound, trigger_alert
  - Visual identification of trading opportunities

**Trading Strategy:**
When ratio crosses bounds:
- **Above 1.05**: ABC overvalued vs DEF → potential short ABC / long DEF
- **Below 0.95**: ABC undervalued vs DEF → potential long ABC / short DEF

**Setup:**
```bash
cd forage-jpmc-swe-task-3
npm install
npm start  # Frontend on port 3000
# Ensure server3.py running in datafeed/ folder
```

## Skills Demonstrated

### Full-Stack Development
- **Backend**: Python HTTP server, REST API design, multithreading
- **Frontend**: React component architecture, TypeScript interfaces, state management
- **Integration**: Client-server communication, real-time data pipelines

### Financial Technology
- **Market Data**: Bid/ask prices, order books, mid-price calculations
- **Trading Signals**: Price correlation, ratio trading strategies, threshold-based alerts
- **Real-time Processing**: 100ms data updates, continuous streaming, live visualization

### Technical Skills
- **Languages**: Python, TypeScript, JavaScript, HTML, CSS
- **Frameworks**: React, Node.js, Express-style routing
- **Libraries**: JPMorgan Perspective, Bootstrap
- **Concepts**: REST APIs, JSON, XMLHttpRequest, setInterval, component lifecycle
- **Architecture**: Producer-consumer pattern, event-driven programming

### Software Engineering Practices
- **Component Design**: Separation of concerns (App, Graph, DataStreamer, DataManipulator)
- **State Management**: React hooks and class component state
- **API Design**: Clean REST endpoints with JSON responses
- **Error Handling**: Try-catch blocks, alert notifications, server reinitializatio
- **Code Organization**: Modular structure, TypeScript interfaces, clear abstractions

## Running the Complete System

**Terminal 1 - Backend Server:**
```bash
cd forage-jpmc-swe-task-3/datafeed
python server3.py
```

**Terminal 2 - Frontend Application:**
```bash
cd forage-jpmc-swe-task-3
npm install
npm start
```

**Browser:**
- Navigate to `http://localhost:3000`
- Click "Start Streaming Data"
- Watch real-time price updates and trading signals

## Key Insights

**What This System Does:**
1. Simulates realistic stock market data for two correlated securities
2. Streams data to frontend at 10 requests/second
3. Calculates price relationships in real-time
4. Identifies statistical arbitrage opportunities
5. Visualizes multi-metric financial data with institutional-grade tools

**Real-World Applications:**
- **Pairs Trading**: Exploiting temporary price divergences between correlated assets
- **Market Making**: Monitoring bid-ask spreads across instruments
- **Risk Management**: Tracking correlation breakdowns between hedged positions
- **Algorithmic Trading**: Automated signal generation for systematic strategies

## Program Information

Completed as part of JPMorgan Chase's Software Engineering Virtual Experience Program on Forage. This hands-on program simulates real financial technology development challenges faced by engineers at major investment banks.

**Program Focus:**
- Financial data processing and visualization
- Real-time systems and streaming architectures  
- React-based trading dashboards
- Quantitative finance fundamentals
