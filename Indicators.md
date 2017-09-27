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
    var macdResults = macd (closingValues);
    console.log(macdResults);
    [..., {c: 190.09, 
           macd: { line: 1.1606644676243283, signal: 1.073581926639526, hist: 0}}]

## Momentum ##
Takes as input a list of _closing_values.   
Returns the input list enriched with the _mom_ attribute.

    var values = [{c:196.35},{c:195.27},{c:193.99},{c:193.14},
                  {c:192.87},{c:192.32},{c:192.88},{c:194.45}, {c:192.62}, {c:192.50}];
    var momValues = mom(values, 1);  // window size = 1
    console.log(momValues);    
    [..., 
       { c: 192.88}, { c: 194.45, mom: 1.579999999999984 },
       { c: 192.62, mom: 0.30000000000001137 }, { c: 192.5, mom: -0.37999999999999545 } ]

## Rate of Change (ROC) ##
Takes as input a list of _closing_ values.
Returns the input list with the new _roc_ values appended.

    var values = [{c:196.35},{c:195.27},{c:193.99},{c:193.14},
                  {c:192.87},{c:192.32},{c:192.88},{c:194.45}, {c:192.62}, {c:192.50}];
    var rocValues = roc (values, 1); // window size = 1
    console.log(rocValues);  
    [..., { c: 192.62, roc: 0.0015599001663894102 },
          { c: 192.5, roc: -0.0019701368726669196 } ]

## RSI ##
## ATR ## 