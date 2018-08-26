# Modeling

We introduce the modeling notation used in LoSTanSiBLE. 

## Trading Intervals

We show the timely sequence of events when the buy/sell signals are available and orders can be placed.
Trading runs in intervals. LoSTanSiBLE computes buy and sell signals at the end of business day for the next business day. 

tbd.

## Buy/Sell Signal

The buy/sell signals are derived from a [technical indicator](https://en.wikipedia.org/wiki/Technical_indicator) of the technical chart analysis. Let's call the technical indicator as _I_.

```
I(t) = BUY, at time t the indicator generates a buy signal. 
I(t) = SELL, at time t the indicator generates a sell signal. 
```
As a result, we define the following sets comprising all times t at which the indicator generates a signal.
```
t_buy = { t : I(t) = BUY }
t_sell = { t : I(t) = SELL }
```
The elements of t_buy and t_sell can be ordered.
```
t_buy,0 < t_buy,1 < ..< t_buy,k < t_buy,k+1 < .. < t_buy,n 
where t_buy,k happens before t_buy,k+1 
```
The same applies for t_sell,n. 

The technical indicator alternates buy and sell signals with each other, i.e. 
```
... t_sell,m-1 < t_buy,k < t_sell,m < t_buy,k+1 ...
```

## Modes of Balances

The signals t_buy,k, t_sell,m are defined as above. Balance is a function of the capital available after selling shares of a stock.

The sell signal happens at t_sell,m. The shares are sold the day after, i.e. at time 1+t_sell,m. 
Balance depends on the price signal at time 1+t_sell,m. 
```
balance(t_sell,m) = shares * price(1 + t_sell,m) 
```


* open:
* close: 
* best: 
* worst: 
* mean: 
* random: 


## Other Quantities

The signals t_buy,k, t_sell,m are defined as above. 
Profit is the first derivative of the balance function.
```
profit(t_sell,m) = profit(t_sell,m; t_sell,m-1) = balance(t_sell,m) - balance(t_sell,m-1)  
```

