# Alladin.io Public Ticker API

## Ticker

Ticker is a summary of information about the current status of an exchange.

### Overview

The Public API can be accessed under `/api/v1/ticker/<market>`, e.g, production is `https://alladin.io/api/v1/ticker/BTC-LTC`

An HTTP GET request method should be used to fetch data.

### HTTP Request

`GET /api/v1/ticker/<market>`

### Example Response Of EUR-BTC
`{
   "high":"5070.12000000",
   "last_price":"5060.00000000",
   "low":"5010.23000000",
   "trade_vol":"0.64760000 BTC"
}`

## Available Markets
### EURO Markets

| Markets        | Description          
| ------------- |:-------------:|
| EUR-BTC      | Euro - Bitcoin |
| EUR-LTC      | Euro - Litecoin      |
| EUR-DGB | Euro - Digibyte       |
| EUR-DOGE | Euro - Dogecoin       |
| EUR-RVN | Euro - Ravencoin  |
| EUR-XEM | Euro - NewEconomyMovement |

### BTC Markets 
| Markets        | Description          
| ------------- |:-------------:|
| BTC-LTC      | Bitcoin - Litecoin  |
| BTC-DGB      | Bitcoin - Digibyte      |
| BTC-DOGE | Bitcoin - Dogecoin       |
| BTC-RVN | Bitcoin - Ravencoin       |
| BTC-XEM | Bitcoin - NewEconomyMovement |