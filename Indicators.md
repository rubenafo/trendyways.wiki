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
Takes as input a list of _closing_ values.    
Returns the input list with the _macd_ attribute containing _hist_, _signal_ and _line_ values.

    var closingValues = [..., {c:187.74},{c:188.76},{c:190.09}];
    var macdResults = macd (testData);
    console.log(macdResults);
    [..., {c: 190.09, 
           macd: { line: 1.1606644676243283, signal: 1.073581926639526, hist: 0}}]

## Momentum ##
## Rate of Change (ROC) ##
## RSI ##
## ATR ## 