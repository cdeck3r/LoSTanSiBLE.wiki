# Trade multiple Stocks

As outlined in the [DepotManager](DepotManager) section, a depot is only capable to trade a single stock. If one wants to trade multiple stocks, one will instantiate multiple `Depot` classes. The picture below depicts a trader issuing buy orders for APPL and TSLA. In this example a single `OrderBook` instance is used. Transactions in the orderbook won't effect each other as long as the `Depot` instances were initialized with different stock identifiers.

[[images/MultiDepotBuyOrder.png]]