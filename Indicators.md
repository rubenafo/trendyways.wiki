## Money Flow Index ##
Takes as input a list of _ohlcv_ data (_ohlc_ values plus _volume).    
Returns the input list enriched with the _mfi_ attribute.

    var values = [..., 
                  {h:4161, l:4081, c:4151, v:300}, 
                  {h:4181, l:4110, c:4117, v:255}, 
                  {h:4158, l:4104, c:4111, v:310}];
    var mfiResult = mfi (values, 14); // window size = 14;
    console.log(mfiResult);
    [...., {h:4181, l:4110, c:4117, v:255, mfi:72.71},
           {h:4158, l:4104, c:4111, v:310, mfi:65.73}];

## MACD ##
## Momentum ##
## Rate of Change (ROC) ##
## RSI ##
## ATR ## 