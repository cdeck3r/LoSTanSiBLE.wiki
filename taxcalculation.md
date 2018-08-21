# Tax Calculation in DepotManager

As mentioned in the [introductory example](orderfees) there is a 25% tax on gross profits. The calculation is not trivial. Therefore, I limit the DepotManager's capability to a _single-stock-only_ depot. The depot can only keep track of a single stock. Manage several stocks must utilize several instances of the `Depot` class.

## Step 1: Tax Calculation after Sell Order

A depot only contains a single stock. Each depot calculates the tax separately.
The `Depot` object calls the tax calc function each time when a sell order is executed.

1. total order volume sum of all buy orders in orderbook, _tot_buy_
1. total order volume sum of all sell orders in orderbook, _tot_sell_
1. total worth of depot at the date of tax calc, _tot_depot_ = mean( shares' buy price ) * _tot_shares_depot_  
1. compute overall _gross_profit_ = _tot_sell_ - (_tot_buy_ - _tot_depot_)
1. compute overall _tax_ = 0.25 * _gross_profit_ 

**Note:** The depot's worth is calculated using mean. Actually, when stocks are sold, the FIFO rule applies, i.e. the stocks bought first are sold first. This decides what price is used when calculated the profit. However, this requires a lot of management for an implementation. In LoSTanSiBLE, when we buy stock's shares, we will sell them all before we buy the next one. In this situation, _tot_depot_ will be 0, because _tot_shares_depot_ = 0. As a consequence, calculation of _tot_depot_ does not biased the tax calc, again, only in the situation when we sell all shares before we buy new ones. In other cases, we take the mean of shares' buy prices. Typical options are 

* mean(shares' buy price) - tax approaches a more accurate value when number of stock orders increases
* min(shares' buy price) - tax is overestimated, expected too high
* max(shares' buy price) - tax is underestimated, expected too low
* last transaction's price - _tot_depot_ depends directly on the current stock (sell) price

## Step 2: Tax debt and _tax_ over Time

_gross_profit_:

* if _gross_profit_ > 0, we have realized a profit
* if _gross_profit_ < 0, we have realized a loss

The sign of _gross_profit_ affects _tax_ accordingly.

* if _tax_ > 0, we pay taxes
* if _tax_ < 0, we do not pay tax, but get a tax refund, reducing the realized loss effectively.

The `Depot` object knows a variable _TAX_. Note the all caps writing. _TAX_ stores the tax debt.

* if _tax_ > 0, 
    * _delta_tax_ = _tax_ - _TAX_ // _delta_tax_ is the tax of the current sell order
    * _TAX_ = _tax_ // store the overall tax 
* if _tax_ < 0, _loss_tax_ = (_tax_==0) ? -_TAX_ : _tax_  

## Step 3: Tax and Balance

Finally, as the last step of handling tax, we need to compute a new account balance, _balance_.

* if _tax_ > 0, _balance_ -= _delta_tax_
* if _tax_ < 0, 
    * _balance_ -= max(_loss_tax_, -_TAX_) // we get a max refund of already paid tax
    * _TAX_ += _loss_tax_ // we compute the new tax debt

* Always: _TAX_ = max(_TAX_, 0)

The non-linear max-Operator ensures that a positive tax debt is kept and a negative tax debt is annihilated.
The overall loss is always computed across all buy and sell orders within the `Broker`.

At the end of the year, we may have a one of the following situations

* _TAX_ > 0: the sum of tax we have paid throughout the year. 
* _TAX_ = 0: no tax debt left
