<p align="center"><img src="https://user-images.githubusercontent.com/77513676/284324826-e159c631-0943-496c-a140-4daaf2c6abb6.png"></p>

[_View larger image_](https://user-images.githubusercontent.com/77513676/284324826-e159c631-0943-496c-a140-4daaf2c6abb6.png)

Starting with version 1.1.0 the project was transformed into two parts:
* Crypto exchanges API/WSS async wrapper with gRPC powered server [exchanges-wrapper](https://github.com/DogsTailFarmer/exchanges-wrapper)
* This package, for free unlimited trading on crypto exchanges SPOT market (Binance, Bitfinex, Huobi, OKX, Bybit,). It is ready-to-use trading strategy that also can be used as a template for implementing your own ideas.

Strategy logic realized at executor.py and trading parameters settings in the cli_X_AAABBB.py (cli_0_BTCUSDT.py)

You can modify them for your needs. See [For developers](https://github.com/DogsTailFarmer/martin-binance/wiki/For-developers) section.
