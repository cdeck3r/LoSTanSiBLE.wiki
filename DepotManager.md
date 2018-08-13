# DepotManager

The DepotManager implements the logic of buying and selling stocks and the effect on a bank account's balance. Years ago, when I was a student, I played around with [Merchant of Venice](http://venice.org.nz/) tool. I was amazed by its paper trading module, because it included transaction fees. However, for this project I could not find a similar paper trading functionality or library implementing the German tax on profits and fee structure of my bank.

## Design

I started from scratch and sketched the UML design using [StarUML](http://staruml.io). I support python code generation by a module one can install.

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
