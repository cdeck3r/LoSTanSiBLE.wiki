# Modeling

We introduce the modeling notation used in LoSTanSiBLE.

## Trading Intervals

We show the timely sequence of events when the buy/sell signals are available and orders can be placed.
Trading runs in intervals. LoSTanSiBLE computes buy/sell/hold signals _s_ at the end of each business day for the next business day. The timeline is expressed as follows

![\begin{array}{lcl}
t_{s}&:& \text{signal at time s, i.e. at the end of business day s}\\
t_{s+1}&:& \text{signal at time s+1, i.e. at the end of the next business day}
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20t_%7Bs%7D%26%3A%26%20%5Ctext%7Bsignal%20at%20time%20s%2C%20i.e.%20at%20the%20end%20of%20business%20day%20s%7D%5C%5C%20t_%7Bs&plus;1%7D%26%3A%26%20%5Ctext%7Bsignal%20at%20time%20s&plus;1%2C%20i.e.%20at%20the%20end%20of%20the%20next%20business%20day%7D%20%5Cend%7Barray%7D)

The image below shows the sequence of events. During a business day, the stock price has an open price, a high and low price, as well as a closing price. The example below also illustrates what actions follow after a buy signal.

[[/images/TradingInterval.png|Trading Interval]]

## Buy/Sell Signal

The buy/sell signals are derived from a [technical indicator](https://en.wikipedia.org/wiki/Technical_indicator) of the technical chart analysis. Let's call the technical indicator as _I_.

![\begin{array}{lcl}
I(t) &=&  \text{BUY}, \text{at time } t \text{ the indicator generates a buy signal.} \\
I(t) &=&  \text{SELL}, \text{at time } t \text{ the indicator generates a sell signal.}
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20I%28t%29%20%26%3D%26%20%5Ctext%7BBUY%7D%2C%20%5Ctext%7Bat%20time%20%7D%20t%20%5Ctext%7B%20the%20indicator%20generates%20a%20buy%20signal.%7D%20%5C%5C%20I%28t%29%20%26%3D%26%20%5Ctext%7BSELL%7D%2C%20%5Ctext%7Bat%20time%20%7D%20t%20%5Ctext%7B%20the%20indicator%20generates%20a%20sell%20signal.%7D%20%5Cend%7Barray%7D)

As a result, we define the following sets comprising all times t at which the indicator generates a signal.

![\begin{array}{lcl}
t_{buy} &: =&  \{ t_s = t_{s=buy} : I(t_s) = \text{BUY}\} \\
t_{sell} &: =& \{ t_s = t_{s=sell} : I(t_s) = \text{SELL}\}
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20t_%7Bbuy%7D%20%26%3A%20%3D%26%20%5C%7B%20t_s%20%3D%20t_%7Bs%3Dbuy%7D%20%3A%20I%28t_s%29%20%3D%20%5Ctext%7BBUY%7D%5C%7D%20%5C%5C%20t_%7Bsell%7D%20%26%3A%20%3D%26%20%5C%7B%20t_s%20%3D%20t_%7Bs%3Dsell%7D%20%3A%20I%28t_s%29%20%3D%20%5Ctext%7BSELL%7D%5C%7D%20%5Cend%7Barray%7D)

We add an index to each element of ![t_buy](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bbuy%7D) to distinguish them. There is the following relation along the time axis. The kth-BUY signal is at time

![t_{buy,k} = t_{s=buy,k}](https://latex.codecogs.com/svg.latex?t_%7Bbuy%2Ck%7D%20%3D%20t_%7Bs%3Dbuy%2Ck%7D)

The signal after the kth-BUY signal at the end of the next business day is at time

![t_{s=buy(k),1} = t_{s+1}](https://latex.codecogs.com/svg.latex?t_%7Bs%3Dbuy%28k%29%2C1%7D%20%3D%20t_%7Bs&plus;1%7D)

where buy(k) is the kth-BUY signal.

The elements of ![t_buy](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bbuy%7D)
and ![t_sell](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bsell%7D) can be ordered.

![\begin{array}{l}
t_{buy,0} < t_{buy,1} < .. < t_{buy,k} < t_{buy,k+1} < .. < t_{buy,n} , \\
\text{where } t_{buy,k} \text{ happens before } t_{buy,k+1}
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Bl%7D%20t_%7Bbuy%2C0%7D%20%3C%20t_%7Bbuy%2C1%7D%20%3C%20..%20%3C%20t_%7Bbuy%2Ck%7D%20%3C%20t_%7Bbuy%2Ck&plus;1%7D%20%3C%20..%20%3C%20t_%7Bbuy%2Cn%7D%20%2C%20%5C%5C%20%5Ctext%7Bwhere%20%7D%20t_%7Bbuy%2Ck%7D%20%5Ctext%7B%20happens%20before%20%7D%20t_%7Bbuy%2Ck&plus;1%7D%20%5Cend%7Barray%7D)

The same applies for ![t_sell,n](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bsell%2Cn%7D).

The technical indicator alternates buy and sell signals with each other, i.e.

![.. t_{sell,m-1} < t_{buy,k} < t_{sell,m} < t_{buy,k+1} ...](https://latex.codecogs.com/svg.latex?..%20t_%7Bsell%2Cm-1%7D%20%3C%20t_%7Bbuy%2Ck%7D%20%3C%20t_%7Bsell%2Cm%7D%20%3C%20t_%7Bbuy%2Ck&plus;1%7D%20...)

## Modes of Balances

The signals ![t_{buy,k}, t_{sell,m}](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bbuy%2Ck%7D%2C%20t_%7Bsell%2Cm%7D) are defined as above. Balance is a function of the capital available after selling shares of a stock.

The sell signal happens at ![t_{sell,m}](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bsell%2Cm%7D). The shares are sold the day after. Hence, the balance depends on the price signal at time ![t_{s=sell(m),1}](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bs%3Dsell%28m%29%2C1%7D). We identify this time ![t_{s=sell(m),1}](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bs%3Dsell%28m%29%2C1%7D) as the _current business day_. 

![balance(t_{sell,m}) = shares * price(t_{s=sell(m),1}) ](https://latex.codecogs.com/svg.latex?balance%28t_%7Bsell%2Cm%7D%29%20%3D%20shares%20*%20price%28t_%7Bs%3Dsell%28m%29%2C1%7D%29)

The same consideration apply when a buy signal happens. There are several modes how we can acquire the buy/sell price.

* open: always use the open price of the current business day for buy and sell
* close: always use the close price of the current business day for buy and sell
* best: use the current day's low price for buy; current day's high price for sell
* worst: use the current day's high price for buy; current day's low price for sell
* mean: use the mean of high, low, open, close price for buy and sell
* random: random price in the interval [low,high] for buy and sell

## Other Quantities

### Profit

The signals ![t_{buy,k}, t_{sell,m}](https://latex.codecogs.com/svg.latex?%5Cinline%20t_%7Bbuy%2Ck%7D%2C%20t_%7Bsell%2Cm%7D) are defined as above.
Profit is the first derivative of the balance function.

![\begin{array}{lcl}
profit(t_{sell,m}) &=& profit(t_{sell,m}; t_{sell,m-1}) \\
&=&balance(t_{sell,m}) - balance(t_{sell,m-1})
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20profit%28t_%7Bsell%2Cm%7D%29%20%26%3D%26%20profit%28t_%7Bsell%2Cm%7D%3B%20t_%7Bsell%2Cm-1%7D%29%20%5C%5C%20%26%3D%26balance%28t_%7Bsell%2Cm%7D%29%20-%20balance%28t_%7Bsell%2Cm-1%7D%29%20%5Cend%7Barray%7D)

**Note:** In LoSTanSiBLE, the balance calculation is part of the [DepotManager](DepotManager) and considers [order fees](orderfees) and [tax](taxcalculation). As a result, the profit is always the net profit.

### False Signal

A false signal can only be evaluated retrospectively. By looking in the past, we can evaluate, whether the buy/sell signals resulted in a positive outcome. We briefly describe two types of false signals. Recap first, the technical indicator alternates buy and sell signals with each other, i.e.

![.. t_{sell,m-1} < t_{buy,k} < t_{sell,m} < t_{buy,k+1} ...](https://latex.codecogs.com/svg.latex?..%20t_%7Bsell%2Cm-1%7D%20%3C%20t_%7Bbuy%2Ck%7D%20%3C%20t_%7Bsell%2Cm%7D%20%3C%20t_%7Bbuy%2Ck&plus;1%7D%20...)

* Should-not-buy: the current sell price is lower than previous buy price, i.e.

![\begin{array}{lcl}
price(t_{sell,m}) &<& price(t_{buy,k}) \\
profit(t_{sell,m}) &<& 0
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20price%28t_%7Bsell%2Cm%7D%29%20%26%3C%26%20price%28t_%7Bbuy%2Ck%7D%29%20%5C%5C%20profit%28t_%7Bsell%2Cm%7D%29%20%26%3C%26%200%20%5Cend%7Barray%7D)

* Should-not-sell: the last sell price was lower than the current buy price, i.e.

![\begin{array}{lcl}
price(t_{sell,m-1}) &<& price(t_{buy,k})
\end{array}](https://latex.codecogs.com/svg.latex?%5Cbegin%7Barray%7D%7Blcl%7D%20price%28t_%7Bsell%2Cm-1%7D%29%20%26%3C%26%20price%28t_%7Bbuy%2Ck%7D%29%20%5Cend%7Barray%7D)
