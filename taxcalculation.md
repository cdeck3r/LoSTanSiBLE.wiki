# Tax Calculation in DepotManager

As mentioned in the [introductory example](orderfees) there is a 25% tax on gross profits. The calculation is not trivial. Therefore, I limit the DepotManager's capability to a _single-stock-only_ depot. The depot can only keep track of a single stock. Manage several stocks must utilize several instances of the `Depot` class.

## Step 1: Tax Calculation after Sell Order

A depot only contains a single stock. Each depot calculates the tax separately.
The `Depot` object calls the tax calc function each time when a sell order is executed.

1. total order volume sum of all buy orders in orderbook, _tot_buy_
1. total order volume sum of all sell orders in orderbook, _tot_sell_
1. total worth of depot at the date of tax calc, _tot_depot_
1. compute _gross_profit_ = _tot_buy_ - _tot_sell_ - _tot_depot_
1. compute _tax_ = 0.25 * _gross_profit_ 

## Step 2: Tax debt and _tax_ over Time

_gross_profit_:

* if _gross_profit_ > 0, we have realized a profit
* if _gross_profit_ < 0, we have realized a loss

The sign of _gross_profit_ affects _tax_ accordingly.

* if _tax_ > 0, we pay taxes
* if _tax_ < 0, we do not pay tax, but get a  tax refund, reducing the realized loss effectively.

The `Depot` object knows a variable _TAX_. Note the all caps writing. _TAX_ stores the tax debt.

* if _tax_ > 0, _TAX_ += _tax_
* if _tax_ < 0, _loss_tax_ = min(_TAX_, |_tax_|); _TAX_ += _tax_; 
* Always: _TAX_ = max(_TAX_, 0)

## Step 3: Tax and Balance

Finally, in the last of handling tax, we need to compute a new account balance, _balance_.

* if _tax_ > 0, _balance_ -= _tax_
* if _tax_ < 0, _balance_ += _loss_tax_ 

At the end of the year, we may have a one of the following situations

* _TAX_ > 0: the sum of tax we have paid throughout the year. 
* _TAX_ = 0: nothing to pay