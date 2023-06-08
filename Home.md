<p align="center"><img src="https://user-images.githubusercontent.com/77513676/211158537-9332dc9c-d46d-4d61-ab44-f3ad0fc1374c.jpg"></p>

[_View larger image_](https://user-images.githubusercontent.com/77513676/211158537-9332dc9c-d46d-4d61-ab44-f3ad0fc1374c.jpg)

Starting with version 1.1.0 the project was transformed into two parts:
* Crypto exchanges API/WSS async wrapper with gRPC powered server [exchanges-wrapper](https://github.com/DogsTailFarmer/exchanges-wrapper)
* This package, a ready-to-use trading strategy that also can be used as a template for implementing your own ideas.

The system has two modes:
* STANDALONE, for free unlimited trading on crypto exchanges SPOT market (Binance, Bitfinex, Huobi, OKX,).
* python_strategy modules can be used as plug-in trading strategy for multi-exchange terminal
[margin.de](https://margin.de), now you can try its free unlimited trading capabilities.

Strategy logic realized at executor.py and trading parameters settings in the cli_X_AAABBB.py (cli_0_BTCUSDT.py)

You can modify them for your needs. See [For developers](https://github.com/DogsTailFarmer/martin-binance/wiki/For-developers) section.
