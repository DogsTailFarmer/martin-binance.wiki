_Setup all mentioned trade parameter at the top of cli_X_AAABBB.py_

Where X is exchange number, see it in ms_cfg.toml and AAABBB is trade pair, for example BTCUSDT on Binance is cli_9_BTCUSDT.py

### Place grid
The main parameters for the strategy are grid parameters. Specify the trade direction for the first cycle.
If START_ON_BUY = True, a grid of buy orders will be placed and take profit will be for sale.

Specify the deposit size for the first cycle in the desired currency, and the number of grid orders.
These are related parameters, there is a limit on the minimum size of the order,
so a many orders if the deposit is insufficient will not pass the verification during initialization.

The size of the order in the grid calculated according to the law of geometric progression,
while the MARTIN parameter is a coefficient of progression.

The first order, the price of which is closest to the current one is the smallest in volume.
[On calculation of the volume of the first order.](https://github.com/DogsTailFarmer/martin-binance/discussions/57#discussion-5167551)

To avoid the execution of the first order "by market" its price set with a slight offset,
which is determined by the parameter PRICE_SHIFT.

#### Shift grid orders
It happens that when place a grid, the price goes in the opposite direction. There is no point
in waiting in this case, we need to move the grid after the price.
For this there are SHIFT_GRID_DELAY. Configure them or leave the default values.

#### Adaptive overlap price for grid
The range of prices that overlaps the grid of orders affects profitability directly 
and must correspond to market conditions. If it is too wide combined with small number of orders,
the cycle time will be too long, and most of the deposit will not be involved in turnover.
With a small overlap, the entire order grid will be executed in a short time, and the algorithm will be reversed,
while the profit on the cycle not fixed.

The overlap range can be fixed. Then it is defined by OVER_PRICE = xx and ADAPTIVE_TRADE_CONDITION = False.

For automatic market adjustment, ADAPTIVE_TRADE_CONDITION = True. In this case, the instant value
of the Bollinger Band on 20 * 1 hour candles used to calculate the overlap range. The minimum values
are limited by the exchange limit for minimal price change per one step combined with number of orders.

For fine-tuning there is KBB parameter. By default, value 2.0 is used to calculate Bollinger curves.

The over price value update before the start of the new cycle and periodically refreshed.
If the market condition change exceeds the set limits, the grid is updated (does not apply in reverse cycle).

#### Quantity of grid orders
Two parameters determine the number of orders, ORDER_Q and OVER_PRICE. For start cycle and parameter
ADAPTIVE_TRADE_CONDITION = False, these are absolute and fixed values.

For Reverse cycle or parameter ADAPTIVE_TRADE_CONDITION = True they specify the density of grid orders.
At the same time, the larger the range of overlap, the more orders there will be.
When calculating, the exchange's restrictions on the minimum order size and price step taken into account
and thus limit the maximum number of orders.

For Reverse cycle, this is especially important, since with large price fluctuations we will have to sweep
a very large range, 30-50% or more. In which case an adaptive number of orders will allow to do this as efficiently
as possible.

#### Fractional creation of grid
For successful trading, the speed of the bot response to price fluctuations is important.
When testing on Bitfinex, I noticed that when placed a group of orders,
the first 5 are placed quickly, and the remaining ones with a significant delay. Also, the more orders,
the longer it takes to shift the grid.

Therefore, I added the parameter GRID_MAX_COUNT, which specifies the number of initial orders to be placed.
Then, two options performed. First, the grid shift function triggered. Second, one of the placed grid orders executed,
and after successful creation of the take profit order, the next part *GRID_MAX_COUNT* of hold grid orders added.
If total count of active grid orders more than ORDER_Q and hold grid not exhaust each next placed one
after filling one grid order, until the hold list exhausted.
 
Thus, we always have a given number of active orders to respond to price fluctuations and have a large range
of price overlap. Then, we do not risk running into the ban from exchange for exceeding the limit.

#### Logarithm price option
You can increase the share of the deposit in turnover when calculating the price for grid orders using not a linear,
but a logarithmic distribution. The density of orders near the current price will be higher,
which increases the likelihood of their execution.

Use LINEAR_GRID_K parameter and see '/doc/Model of logarithmic grid.ods' for detail.

### Reverse
It happens that all grid orders completed. Then we believe that we successfully bought the asset,
and place a take profit order. Instead of one order, we place a grid, which ensures the break-even strategy.
The grid parameters change dynamically, depending on the market conditions, accumulated deposit
during execution of the Reverse cycle, and the specified profitability parameters.

With each successful completion of the reverse cycle, the accumulated profit volume increases,
which reduces the necessary price overlap for the profitable completion of the original cycle.

In order for the algorithm not to work for itself in reverse mode, only half part of the earned profit is reinvested.
Every odd Reverse cycle increase depo, every even - increase Free assets, which can be withdrawal

To boost trade in case of low market volatility: TP order is updated once every 15 minutes, and in Reverse cycle grid update once an hour.

### Grid only
You can buy/sell asset with grid options at the best price at the moment.
Grid parameters are calculated as usual, except the grid shift price threshold, which is calculated on
the basis of the Bollinger Band indicator with a period of 15 minutes. In the Bye cycle, the threshold is set at the
lower limit, for "Sell" it is set at the upper limit. When executing some orders, the grid shift mode remains ACTIVE,
which allows us to complete the cycle regardless of the price move.

To do this, set the parameter ```GRID_ONLY = True```

In this case, the take-profit order will not be placed and Reverse cycle not started. After filling all grid orders
strategy goes to STOP state.

Another option is to set the parameter ```USE_ALL_FUND = True```, which switch-on the mode of continuous Buy/Sell of an
asset. In this case, the entire available volume will be converted at the best price and the program will go into
standby mode. The transfer or deposit of the asset activates the conversion mode.

>This mode (on the master account) is convenient in combination with the ```COLLECT_ASSETS``` parameter
(on the sub-account). Available funds earned in a sub-account are automatically transferred to a master account,
where they are automatically converted into the selected stablecoin currency.

### Place take profit order
As the grid orders executed, the volume of the take profit order sums up their volume,
price averaged and increased to override the fees and earn the specified profit.

Do not set PROFIT too large. This reduces the probability of executing a take profit order
with small price fluctuations. I settled on a value of about 0.1 - 0.25 The fee amount will be added to this value.

For adaptive calculate profit before place order you can set PROFIT_MAX (0.5 - 0.85).
Then its value will be set in the range from PROFIT to PROFIT_MAX. Calculation based on Bollinger Band
indicator.

### Restart
When take profit order executed the cycle results recorded, the deposit increased by the cycle profit,
and bot restarted.

### Fee options
To correctly count fees for MAKER and TAKER, you must set the FEE_MAKER and FEE_TAKER parameters.

For fee processing in first or second currency only, like as HTX on HTX or BNB on Binance, use `FEE_FIRST = True` or `FEE_SECOND = True`

Attention: the commission, which is charged in the third coin (HTX or BNB, for example), is taken into account in the calculation of income and accumulated on account at current pair assets and must be converted in third asset for payment of commission.

### Keeping level of first asset
![image](https://github.com/DogsTailFarmer/martin-binance/assets/77513676/82bafaea-8b4d-4138-a7de-ccae1fa421e2)

In this case, if the commission is charged in a third currency, you need to monitor its availability on the main (HTX) or sub-account.
To maintain a given balance of the desired asset, launch a separate pair on the main account, where free funds are accumulated with the following parameters:
```Python
ex.SYMBOL = 'HTXUSDT'                 # Using HTX as an example, the commission is charged from HTX to the main account
ex.AMOUNT_FIRST = Decimal('1500000')  # Target level of first (HTX) asset
ex.AMOUNT_SECOND = Decimal('20')      # Depo in second coin (USDT) for Buy cycle
ex.START_ON_BUY = True                # First cycle direction
ex.GRID_ONLY = True
ex.COLLECT_ASSETS = False
```

Thus, as HTX is spent to pay the commission, as soon as the level falls below the target and there is a sufficient amount of USDT, the buying cycle starts.

### Maintaining a supply of BNB in ​​a sub-account to pay fees
**Implemented for Binance sub-accounts only**

To receive a commission discount you must:
  + enable the option in the account settings on the exchange _use BNB to pay commission_
  + have enough BNB in ​​the sub-account in addition to the pair assets

The process of supplying working sub-accounts with BNB is now automated. To understand, a view from above:

* The working strategy on the sub-accounts generates profit
* Using [Asset management](https://github.com/DogsTailFarmer/martin-binance/wiki/How-it's-work#asset-management) the profit is accumulated on the master sub-account
* Using the [Keeping level of first asset](https://github.com/DogsTailFarmer/martin-binance/wiki/How-it's-work#keeping-level-of-first-asset) settings, the specified volume of BNB is maintained on the master sub-account
* These settings force the working pair to monitor the BNB level and generate a request to the strategy on master sub-account for replenishment (the strategy on the master sub-account and working strategies must be launched on the same instance, `funds_rate.db` is used to the BNB transfer request):
```Python
ex.FEE_MAKER = Decimal('0.075')  # standard exchange Fee for maker
ex.FEE_TAKER = Decimal('0.075')  # standard exchange Fee for taker
ex.FEE_FIRST = False  # For example fee in BNB and BNB in pair, and it is base asset
ex.FEE_SECOND = False  # For example fee in BNB and BNB in pair, and it is quote asset
# Setting for auto deposit BNB on subaccount for fee payment. For Binance subaccount only.
# See also https://github.com/DogsTailFarmer/martin-binance/wiki/How-it's-work#keeping-level-of-first-asset
ex.FEE_BNB = {
    'id_exchange': 0,                               # Where collected assets and keeping BNB volume
    'symbol': 'BNB/USDT',                           # Specified on the source strategy (id_exchange above)
    'email': 'sub-account@email.com',               # Email registered on this subaccount
    'target_amount': '0',                           # BNB in USD equivalent, no less than min_notional
    'tranche_volume': '0'                           # BNB in USD equivalent, no less than min_notional
}
```

### Deposit and withdraw assets on active strategy
**Depositing Asset**:
* There is no limitation on depositing assets. Depositing any asset from pair within an active strategy will involve them in active trading, leading to adjustments of internal variables and, if necessary, re-balancing of orders.

**Withdrawing Asset**:
* Employ [Asset management](https://github.com/DogsTailFarmer/martin-binance/wiki/How-it's-work#asset-management) to extract accrued profits without halting the strategy's operation.
* For preferred withdrawal while minimizing working capital, await the completion of the active cycle. Utilize Telegram-based management to stop the strategy, withdraw the asset, adjust initial parameters, and relaunch the strategy.
* You can also withdraw all available funds (not locked in orders) at any time. Depending on the strategy's state, this may have unintended consequences.

### Telegram
You can use Telegram to interact with the strategy. Next are a few simple steps:
* Register bot
* Generate SSL certificates
* Set up configuration files
* Launch a Telegram proxy server

#### Create Telegram bot
* Register [Telegram bot](https://t.me/BotFather)
* Get token
* Find chat_id. Just start [IDBot](https://t.me/username_to_id_bot) and get chat_id

### Generate ssl certificates
```Console
mkdir ~/.MartinBinance/keys
cd ~/.MartinBinance/keys
```
Proxy Service pair
```
openssl req -x509 -days 365 -newkey rsa:2048 -nodes -subj '/CN=localhost' --addext 'subjectAltName=IP:aaa.bbb.ccc.ddd' -keyout tlg-proxy.key -out tlg-proxy.pem
```
Where `aaa.bbb.ccc.ddd` is the IP address your Telegram-proxy

Client pair
```
openssl req -x509 -days 365 -newkey rsa:2048 -nodes -subj '/CN=localhost' -keyout tlg-client.key -out tlg-client.pem
```
If the client and proxy server are located on different instances, simply duplicate all certificates in the `~/.MartinBinance/keys` folder.

* After create environment specify this data into ```/home/ubuntu/.MartinBinance/config/ms_cfg.toml```, use template.

```Toml
[Telegram]
tlg_url = "https://api.telegram.org/bot"
tlg_proxy_host = "aaa.bbb.ccc.ddd"  # IP Proxy for Telegram
tlg_proxy_port = 50061
chat_id = "*** Place channel_id there ***"
heartbeat = 10  # sec

   [[Bots]]
   id_exchange = [0, 4, 8]  # 'Binance', 'Demo - Binance', 'Binance US'
   token = "********** Place Token for Telegram bot there ***********"

   [[Bots]]
   id_exchange = [1, 5]  # 'Demo - OKEX', 'OKEX'
   token = "********** Place Token for Telegram bot there ***********"

   [[Bots]]
   id_exchange = [2, 6]  # "Demo - Bitfinex", "Bitfinex"
   token = "********** Place Token for Telegram bot there ***********"

   [[Bots]]
   id_exchange = [3, 9]  # "Demo - Bitfinex", "Bitfinex"
   token = "********** Place Token for Telegram bot there ***********"
```

#### Start Telegram proxy service
IMPORTANT: one instance for all strategies, even if they are running on different VPS

You can run `martin_binance/telegram_proxy/tlg_proxy.py` in terminal or install it as service, to do this use `martin_binance/service/tlg-proxy.service`

For use Telegram with specific strategy setup ```cli_XX_AAABBB.py```:

```
ex.TLG_SERVICE = True  # Enable Tlg bot service
```

#### Telegram notification
Basic information about the state of the bot, for example, about the start and results of the cycle,
can be sent to Telegram bot.

<p align="center"><img src="https://user-images.githubusercontent.com/77513676/198888456-5d1af806-d0f3-42dd-be03-dad57669e6a7.png"></p>

#### Telegram control
* status - get current status
* stop - stop after end of cycle (if current cycle is reverse - only after back to direct cycle)
* end - stop after end of cycle, direct and reverse, no difference
* restart - save current state, reload config and restart
* exit - Exit from apps as `Ctrl-C` locally

All commands are sent as a _reply_ to message from desired strategy. Use simple text message or menu items. For use menu 
after first run strategy in Telegram bot use /start command once.
If all is normal, you will receive a confirmation that the system has received the command within 10 seconds.

### Save data for external analytics
Analytic subsystem is not mandatory and has no impact on trading strategy. From 3.0.16 you can use `SAVE_ASSET = False` parameter for disable this feature.  This can be useful if:
* you want to save resources if you don't need this feature overall
* if bots for one (sub)account are running on different VPS instances, then this feature should be disabled on one of them to avoid data duplication in the consolidated analytics.

All data collected into ```funds_rate.db```

Cycle time, yield, funds, initial cycle parameters, all this for all pairs and exchanges where this bot launched.

It Sqlite3 db with very simple structure, in table t_funds each row is the result of one
cycle with parameters and result.

Now I'm use [prometheus](https://github.com/prometheus/client_python) -> [Grafana](https://grafana.com/)
for calculate and visualization analytic data. It's useful. You can use funds_rate_exporter.py for start.
Find it into repository. 

Also, you can try the ```martin_binance/service/grafana.json``` as example of consolidated report.

### Consolidated asset valuation
If you have several trading pairs on different exchanges, then regular valuation of the asset is a very time-consuming
task.

<p align="center"><img src="https://github.com/DogsTailFarmer/martin-binance/blob/af90c039b5d19fd09551b0ddbbcad944ae84a0a9/doc/graf1.png"></p>

At the end of each trading cycle, deposit data recorded for each currency. Once a day, the current currency rate to USD
is queried. In ```funds_rate_exporter.py``` of times per minute calculated data for unloading in
[prometheus](https://github.com/prometheus/client_python). An example of a summary report implemented on Grafana
located above.

To receive quotes, you need to get the free API key on [CoinMarketCap](https://coinmarketcap.com/api/pricing/).
Specify the key at the top of the ms_cfg.toml and start ```funds_rate_exporter.py``` as service. For Ubuntu,
you can use ```/service/funds_export.service``` 

### Asset management
The result of working in the reverse cycle is a gradual accumulation of assets that are not included in the turnover
and can be withdrawn. With a significant number of trading pairs on several sub-accounts, this is a rather laborious
task. First, you need to transfer the available funds to one account and convert these assets into one coin.

Starting from version 1.2.10, the function of automatic transfer of free funds from operating sub-accounts to the main
account is implemented.

In this case, the main account is not used for trading, it serves for asset management:
accumulation, conversion, distribution, withdrawal.

### Monitoring and convert crypto assets into stable coin

Successful operation of many trading strategies requires a regular inflow of small amounts of cryptocurrency and stablecoins to the main account. This strategy can be used for automatic conversion of cryptocurrencies into stablecoins.

**Main Use Cases:**

- Multiple working strategies on several sub-accounts, accumulating free profits on the main account  
  - A separate pair for converting each crypto asset  
  - Cyclic execution of a predefined list (preferred option, saves resources)

In both cases, for each asset that needs to be converted, the following pair must be configured: `.MartinBinance/cli_0_BTCUSDT.py`:

```python
ex.START_ON_BUY = False  # First cycle direction
ex.AMOUNT_FIRST = Decimal('0')  # Deposit for Sale cycle in first currency
ex.USE_ALL_FUND = True  # Use all available funds for initial cycle or all-time for GRID_ONLY
ex.AMOUNT_SECOND = Decimal('0')  # Deposit for Buy cycle in second currency

ex.GRID_ONLY = True  # Only place grid orders for buy/sell asset
ex.COLLECT_ASSETS = False  # Transfer free assets to main account, valid for sub-account only
```

These are general settings. The goal is to sell all crypto as quickly as possible under the best current conditions. All available cryptocurrency is converted into a stablecoin by placing a grid of orders. A take-profit order is not placed. Price changes are monitored, and the grid is re-submitted if necessary. After the sale cycle, the balance is monitored, and if a new deposit of crypto arrives, the cycle is repeated.

In this case, each script runs in a separate terminal window, one per cryptocurrency that needs to be converted.

If you set the parameter:

```python
ex.GRID_ONLY_EXIT = True  # Exit after selling the asset
```

after the time specified in:

```
martin_binance/params.py 
```
```
GRID_ONLY_DELAY = 25 * 60  # sec delay before trying to restart GRID_ONLY cycle or exit
```

the current status is saved, and the program exits. For cyclic restarting, use the script:

```
.MartinBinance/cli_0_ASLISTUSDT.py
```

In this script, set the parameters as follows:

```python
ID_EXCHANGE = 0
BASE_ASSET = 'USDT'
ASSETS = ['BTC', 'ETH']
```

Then start a single scheduler script:

```
.MartinBinance/cli_0_ASLISTUSDT.py
```

which cyclically runs scripts for each pair.

### Recovery after any reason crash, restart etc.
* Auto for Network failure, exchange timeout etc. 
* Auto recovery after restart with full implemented Tmux install (Linux only)
* For manual restart with save order and load last state run ```./cli_X_AAABBB.py 1```
