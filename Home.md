**Sample rest service url - **
```
localhost:8080/mpt/analysis
```
**Sample request - **
```
{
"portfolios":[
	{"name":"Aggressive", "meanReturnRate":9.4324, "standardDeviation":15.675},
	{"name":"Conservative", "meanReturnRate":6.189, "standardDeviation":6.3438}
	],
"intialAmount":100000,
"inflationRate":3.5,
"numberOfyears":20,
"numberOfSimulations":100000
}
```

**Sample response - **
```    
[
    {
        "portfolioName": "Conservative",
        "bestCase": "221661.50957926462",
        "worstCase": "111187.2433381082",
        "median": "157256.93532423547"
    },
    {
        "portfolioName": "Aggressive",
        "bestCase": "555077.6923566848",
        "worstCase": "102438.11813361217",
        "median": "244255.86300220524"
    }
]
```    