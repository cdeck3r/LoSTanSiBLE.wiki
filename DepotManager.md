# DepotManager

The DepotManager implements the logic of buying and selling shares of a single stock and the effect on a broker account's balance. Years ago, when I was a student, I played around with [Merchant of Venice](http://venice.org.nz/) tool. I was amazed by its paper trading module, because it included transaction fees. However, for this project I could not find a similar paper trading functionality or library implementing the German tax on profits and fee structure of my broker.

## Design

I started from scratch and sketched the UML design using [StarUML](http://staruml.io). It supports python code generation using the appropriate module from StarUML's extension manager.

[[/images/DepotManager.png|DepotManager UML design]]

## Code Generation

The code generation is simple, but effective. It save some repeated typing of definition. Inheritance works well. Other associations form the design above were not generated. So, I added a appropriate instance variables. The example below shows the generated code of the class `Depot`.

```
#-*- coding: utf-8 -*-

class Depot:
    """Depot handles all buying and selling of stocks."""
    def __init__(self):
        self.broker = None
        self.orderbook = None
        self.stock = None

    def Depot(self, broker, orderbook, stock):
        pass

    def buy(self, date, shares, price):
        pass

    def sell(self, date, shares, price):
        pass
```

## Limitations

Please be aware of the following limitations

* An instance of the `Depot` class can only handle a single stock. The stock is provided in its constructor and cannot be altered afterwards. This limitation is motivated by the complexity of the [tax calculation](taxcalculation).
* An instance of an `OrderBook` class may serve multiple `Depot` instances. However, the stock identifier serves as single criteria to distinguish between orders from different `Depot` instances. 

**WARNING:** Multiple `Depot` instances with the same stock identifier which utilize the same `OrderBook` instance will unintentionally effect each other. In this case, please separate them by instantiate multiple `OrderBook` instances, one for each `Depot` instance with the same stock identifier.

An example how to trade multiple stock using single-stock `Depot` instance is describe here: [Multi Stock Trading](multistocktrading)