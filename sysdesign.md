# System Design Overview

The LoSTanSiBLE system design combines a technical chart indicator with a deep learning (DL) stock price prediction.
The technical indicator computes buy and sell signals which shall be confirmed or rejected by using the price prediction model. The design objective is to lower the false signals rate within the buy/sell policy.

## Overview

Major components:

* Technical indicator: [MACD](http://www.forexabode.com/forex-school/technical-indicators/macd/) trend indicator; generates buy/sell signals
* Price prediction: RNN or similar DL time series predictor
* Confirmator: support the trend indicated by buy/sell signal

[[/images/SystemDesign.png|System Design]]

The design shall support the investigation on parameters specifically suitable for a selected single stock. We want to map the hyperparameter space (P) and gain an understanding of the effects of various parameter sets.


## Confirmator

The confirmator shall support the trend indicated by buy/sell signal. The following sketch illustrates the concepts when confirm or reject a buy signal.

[[/images/confirmator.png|Confirmator]]
