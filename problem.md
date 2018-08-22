# Problem Statement

We describe details of the context and a specifically formulated problem. We show the timely sequence of events when the buy/sell signals are available and orders can be placed.

## Problem Context

Due to the limited budget, the trader will only _invest in a single stock_ in order to keep order fees at a minimum. Limited resources constrain the trader to place orders only for the next business day. 
By design, LoSTanSiBLE utilizes a single technical chart indicator to derive buy/sell signals.
This makes the system easy to understand. However, in this situation it is fatal, if the indicator gives false signals. 

## Problem formulation

As the result of the previously describe context, we will formulate the following problem statement:

> Find a buy/sell policy, specifically designed for a single stock only depot, which minimizes false signals.

This comprises

* fine-tuning of the parameters of the technical chart indicator, and 
* a safeguard against false signals

## Trading Intervals

Trading runs in intervals. 
LoSTanSiBLE computes buy and sell signals at the end of business day for the next business day. 

tbd.