![architecture-0](https://github.com/DogsTailFarmer/martin-binance/assets/77513676/15fbe7fc-a363-4503-ab6e-4225ca7af5c8)
[View large](https://private-user-images.githubusercontent.com/77513676/311525567-15fbe7fc-a363-4503-ab6e-4225ca7af5c8.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTAwODkwMTgsIm5iZiI6MTcxMDA4ODcxOCwicGF0aCI6Ii83NzUxMzY3Ni8zMTE1MjU1NjctMTVmYmU3ZmMtYTM2My00NTAzLWFiNmUtNDIyNWNhN2FmNWM4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzEwVDE2MzgzOFomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTFjNzEzNmY4NGM2NTEzODY0MmNiZTdlODM5MzQ5NTlmZGJiZjliNmRlOGMxOTc3MDk1ZjgzNTQxZWFmYjYxZWImWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.mMJ17nZyhARsiLJnHsc0MZaMUbZRWAF3oSTbSpMDoyo)

Starting with version 1.1.0 the project was transformed into two parts:
* Crypto exchanges API/WSS async wrapper with gRPC powered server [exchanges-wrapper](https://github.com/DogsTailFarmer/exchanges-wrapper)
* This package, for free unlimited trading on crypto exchanges SPOT market (Binance, Bitfinex, Huobi, OKX, Bybit,). It is ready-to-use trading strategy that also can be used as a template for implementing your own ideas.

Strategy logic realized at executor.py and trading parameters settings in the cli_X_AAABBB.py (cli_0_BTCUSDT.py)

You can modify them for your needs. See [For developers](https://github.com/DogsTailFarmer/martin-binance/wiki/For-developers) section.
