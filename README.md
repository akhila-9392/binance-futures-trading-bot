# Binance Futures Testnet Trading Bot

## Objective
A simplified Python trading bot that places MARKET and LIMIT orders on Binance Futures Testnet (USDT-M).

## Features
- Market & Limit orders
- BUY / SELL support
- CLI input
- Input validation
- Structured logging
- Error handling

## Setup

1. Clone the repository
2. Create virtual environment
3. Install dependencies:
   pip install -r requirements.txt
4. Create .env file:
   API_KEY=your_key
   API_SECRET=your_secret

## Run Examples

Market Order:
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

Limit Order:
python cli.py --symbol BTCUSDT --side BUY --type LIMIT --quantity 0.001 --price 30000

## Logs
Logs are stored in logs/trading_bot.log

## Assumptions
- Binance Futures Testnet account is active
- API keys are valid