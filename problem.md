# Problem Statement

First, we refine the previously idea of LoSTanSiBLE and describe details of the context. Finally, we state the concrete problem. 

## Problem Context and Assumptions

Due to the limited budget, the trader will only _invest in a single stock_ in order to keep order fees at a minimum. Limited resources constrain the trader to place orders only for the next business day. 
By design, LoSTanSiBLE utilizes a single technical chart indicator to derive buy/sell signals.
This makes the system easy to understand. However, in this situation it is fatal, if the indicator gives false signals. 

These are the key assumptions of the LoSTanSiBLE context:

* Single stock only. 
* Account is loaded with an initial balance. No recharge permitted. 
* A single technical chart indicator generates buy and sell signals once at the end of business day.
* When a buy signal happens, LoSTanSiBLE buys shares at the next business day.
* When a sell signal happens, LoSTanSiBLE sell shares at the next business day.
* BUY action: buy as many shares as the available balance allows.
* SELL action: always sell all shares.

## Problem Formulation

As the result of the previously describe context, we will formulate the following problem statement:

> Find a buy/sell policy, specifically designed for a single stock only depot, which minimizes false signals.

This comprises

* fine-tuning of the parameters of the technical chart indicator, and 
* a safeguard against false signals

