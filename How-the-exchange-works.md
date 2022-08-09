The Frivolous Stonks Exchange (FSE) is not an actual stock exchange, and no real money or anything of value can be traded through it. A server's "stock" is really just an index indicating how active a server is, to simplify. A server's stock can, of course, rise or fall quite a bit depending on how people trade it, and how that works is what this page aims to explain.

The FSE differs quite a bit from how a real stock exchange would work. It's only called a "stock exchange" because it's a concept that most people understand as being primarily driven by trades, and is, overall, a useful analogy.

# How do I join?
Joining the FSE is as easy as adding the FSE bot to your server. However, your server does not become part of the exchange until the exchange's next minutely update (see below). When you remove the bot, it is no longer part of the exchange.

# How is a server's stock price determined?
In short, a server's stock is determined mostly by trades between users, and is also influenced somewhat by how active and how large the server is.

## Trading
Stock prices are primarily determined by trading between users. When a trade occurs, the stock's price becomes the price upon agreed in that trade. For buying/selling stocks, there are two types of orders:
* **Limit order** -- You specify the price you want to buy/sell the stock at, and you go into a queue with all the other people who want the stock for that price. For example, if you place a limit order to buy 1 stock at $4, your order only gets fulfilled once you get to the front of the queue *and* there's someone else willing to sell you a stock at exactly $4.
* **Market order** -- You don't get to choose the price you buy/sell stock at; instead, you get whatever price is available right now. This is always faster than a limit order because, unless nobody else wants to buy/sell that stock, your order will be fulfilled instantly.

## Server activity
In addition to trading, server activity also influences a stock price. In fact, a server's stock price actually starts out as an index of its activity levels (this is referred to internally as the "true price"), and then may drift away from that due to trading. Every minute, the exchange recalculates the index and pulls the stock price back towards that index with a 10% weight. **This prevents the stock price from deviating too far from the index while still allowing traders to have a say in the price.**

## Initial public offerings (IPOs)
*This section TBD*