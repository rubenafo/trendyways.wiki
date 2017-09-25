## Averages ##

All average functions take as first parameter the list of values in _ohlc_ format (open, high, low, close).    
It is not necessary to provide all of them. 

### MA (Moving Average) ###
    var maList = ma ({c:34.4}, {c:35.4}, ..., {c:40.3});    
    console.log(maList);
    {c:34.4}, {c:35.4}, ... {c:40.3, ema:40}

### EMA (Exponential Moving Average) ###

### WMA (Weighted Moving Average) ###