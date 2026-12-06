
# CryptoPanel – Cryptocurrency Trading & Portfolio Management Platform

## Project Overview

CryptoPanel is a full-stack web-based cryptocurrency trading simulation platform developed using PHP and MySQL. The platform provides an integrated environment for monitoring cryptocurrency market trends, managing digital asset portfolios and simulating cryptocurrency trading operations.

By integrating Binance, CoinGecko and TradingView, CryptoPanel combines cryptocurrency market data, interactive financial charts and trading functionality within a responsive web interface.

## Key Features

- **Live Cryptocurrency Prices:** Continuous cryptocurrency price updates through the Binance API.
- **Interactive Trading Charts:** TradingView integration for visualising price movements and market trends.
- **Market Analytics:** Market capitalisation, trading volume and cryptocurrency rankings through the CoinGecko API.
- **Trading System:** Place and cancel buy/sell orders, automate order processing and view transaction history.
- **Portfolio Management:** Track cryptocurrency holdings and available asset balances.
- **Digital Wallet:** Simulated deposits, withdrawal requests and balance management.
- **User Authentication:** Account registration, login, logout, password management and session-based authentication.
- **Administrative Dashboard:** Manage users, monitor orders, review withdrawal requests and track platform revenue.
- **News Management:** Publish and manage cryptocurrency-related news and announcements.
- **Responsive Interface:** Bootstrap-based interface with dedicated user and administrator panels.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap |
| Backend | PHP, MySQLi |
| Database | MySQL |
| Market Data | Binance API, CoinGecko API |
| Data Visualisation | TradingView |
| Development Environment | Apache, XAMPP |

## Getting Started

### 1. Installation and Configuration

1. Clone or download this repository.
2. Install and configure XAMPP.
3. Place the project directory inside the XAMPP `htdocs` directory.
4. Start Apache and MySQL from the XAMPP Control Panel.
5. Create a MySQL database named `cryptopanel`.
6. Import `sqldb/cryptopanel.sql` using phpMyAdmin.
7. Configure the database connection settings in the PHP files.

### 2. Start the Background Services

**Important:** Before accessing the application, both the Price Server and Order Server must be running.

Open two separate terminals in the project directory.

#### Terminal 1 – Price Server

```bash
php php/price_server.php
```

The Price Server continuously retrieves live cryptocurrency prices from the Binance API and updates the MySQL database.

Allow the server to fetch the initial cryptocurrency prices before starting the Order Server.

#### Terminal 2 – Order Server

```bash
php php/order_server.php
```

The Order Server continuously monitors pending buy and sell orders, evaluates them against the latest cryptocurrency prices, processes eligible orders and updates user portfolios and transaction history.

#### For XAMPP Users on Windows

If PHP is not configured in your system PATH, use the following commands in separate PowerShell terminals:

**Terminal 1:**

```powershell
C:/xampp/php/php.exe php/price_server.php
```

**Terminal 2:**

```powershell
C:/xampp/php/php.exe php/order_server.php
```

> **Note:** Both background services must remain running throughout the application session. An active internet connection and a running MySQL server are required. Closing either terminal will stop its respective service.

### 3. Launch the Application

Once Apache, MySQL and both background services are running, open the following URL in your browser:

**User Panel:**

http://localhost/cryptopanel/login.html

**Admin Panel:**

http://localhost/cryptopanel/admin_login.html

Register a new account or log in to start exploring the platform and simulating cryptocurrency trades.

### 4. System Workflow

- The Price Server retrieves live cryptocurrency prices from Binance.
- Retrieved prices are continuously updated in the MySQL database.
- Users monitor market trends and place buy/sell orders.
- The Order Server evaluates pending orders against updated market prices.
- Eligible orders are processed automatically.
- User portfolios, asset balances and transaction histories are updated accordingly.

## Project Objectives

This project demonstrates practical experience in:

- Full-stack web application development.
- Relational database design and management.
- Third-party REST API integration.
- Real-time financial data retrieval.
- Financial data visualisation.
- Background service implementation.
- Automated order-processing workflows.
- User authentication and session management.
- Administrative dashboard development.

## Disclaimer

CryptoPanel is an educational cryptocurrency trading simulation project developed to demonstrate financial technology concepts and full-stack development capabilities.

It is not intended for real-money trading, financial advice or production-level cryptocurrency transactions.

## Developer

**Ohm Panchal**

Computer Science & Engineering

GitHub: https://github.com/Ohm-Panchal
