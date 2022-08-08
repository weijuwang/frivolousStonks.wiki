Parameters in [square brackets] are required; those in {curly brackets} are optional.

## Stock info
If a ticker is not provided, it defaults to that of the server in which the command is being run.
* `/price {ticker}` View the price of a stock.
* `/graph {ticker}` **(Work in progress, do not use)** View the historical price of a stock on a graph.

## User info
* `/balance` View the number of coins you have.
* `/account` View the number of coins you have, your stock holdings, and your pending orders.

## Transactions
If a volume is not specified, it defaults to 1.
If a price is not specified, the order is treated as a market order.
* `/buy [ticker] {volume} {price}` Buy a stock.
* `/sell [ticker] {volume} {price}` Sell a stock.
* `/orderinfo [order id]` View information for a pending order.
* `/cancel [order id]` Cancel a pending order.

## Admin commands
*These commands require the `Manage Server` permission to run.*
* `/setticker [ticker]` Set the server's stock ticker. By default, this is the server's ID.

## Exchange admin commands
*These commands can only be run by the stock exchange's administrators.*
* `/stoptrading` Halt all trading in the entire exchange.
* `/conttrading` Continue trading in the entire exchange.

## Miscellaneous
* `/ping` Ping the bot, and it should reply with "Pong". This is simply used to check whether the bot is online without performing any other actions.