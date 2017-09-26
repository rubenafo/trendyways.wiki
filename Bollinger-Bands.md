Returns the Bollinger Bands (http://www.investopedia.com/terms/b/bollingerbands.asp) of the input provided.   
The input represents _n_ the size of the window and _k_ the sd value of the bands.   
The output contains _ma_ the mean average value, _ub_ upper band and _lb_ lower band.

    var serie = [{c:2.1},{c:4.3},{c:4.5},{c:4.8},{c:5.0},{c:5.8},{c:7.1},{c:9.1}];
    var bbands = bollinger (serie, 5, 2); // n = 5, k = 2
    console.log(bbands);
    [ { ma: 2.1, ub: 4.196091601051824, lb: 0.003908398948176295 },
      { ma: 3.2, ub: 4.2384603988597735, lb: 2.161539601140227 },
      { ma: 3.6333333333333333, ub: 5.503520489743087, lb: 1.7631461769235799 },
      { ma: 3.925, ub: 7.106446212023707, lb: 0.7435537879762921 } ]

