## Floor pivot levels ##
Input: list of _ohlc_ values   
Returns: the input list with a new attribute _floor_ containing _r3_,_r2_,_r1_ resistances, _pl_ pivot level and _s1_,_s2_,_s3_ support values.
   
    var points = [{c:15, h:18, l:5}]
    var floorValues = floorPivots (points); 
    console.log(floorValues);
    [ { c: 15, h: 18, l: 5,
    floor: 
     { r3: 33.33333333333333,
       r2: 25.666666666666664,
       r1: 20.333333333333332,
       pl: 12.666666666666666,
       s1: 7.333333333333332,
       s2: -0.3333333333333339,
       s3: -5.666666666666668 } } ]


## Tom Demarks low and high ##
## Woddies points ##
## Camarilla points ##
## Fibonacci retracements ##