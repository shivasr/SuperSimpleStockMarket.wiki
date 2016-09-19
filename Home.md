# SuperSimpleStockMarket Project

## Overview
This Project contains source code and classes for Super Simple Stock Market which does the below:

a. For a given stock,
	i. Given any price as input, calculate the dividend yield
	ii. Given any price as input, calculate the P/E Ratio
	iii. Record a trade, with timestamp, quantity of shares, buy or sell indicator and traded price
	iv. Calculate Volume Weighted Stock Price based on trades in past 15 minutes

b. Calculate the GBCE All Share Index using the geometric mean of prices for all stocks

## Important Classes
1. com.app.stockmarket.StockExchangeSimulator : Class containing main to run and execute the StockMarket API

2. com.app.stockmarket.StockExchangeAPI : Interface to define operations on stock market to buy/sell stock, create new stock, calculate stock data

3. com.app.stockmarket.AbstractStockExchange : An abstract implemnentation of StockExchangeAPI 

4. com.app.stockmarket.api.IStockAPI : Interface for calculative operations on stock

5. com.app.stockmarket.api.CommonStockAPI: Implementation of IStockAPI on Common type of stocks

6. com.app.stockmarket.api.PreferredStockAPI: Implementation of IStockAPI on Preferred type of stocks

7. com.app.stockmarket.domain.TradeTransaction: Class to encapsulate Trade Transaction Record

[Click to see the Class Illustration](https://drive.google.com/file/d/0BwuG_5pxYjcVdmRCX3J0MkpVb1k/view?usp=sharing)

