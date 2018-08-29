# Alladin.io Public Ticker API

## Ticker

Ticker is a summary of information about the current status of an exchange.

### Overview

The Public API can be accessed under `/api/v1/ticker/<market>`, e.g, production is `https://alladin.io/api/v1/ticker/BTC-LTC`

An HTTP GET request method should be used to fetch data.

### HTTP Request

`GET /api/v1/ticker/<market>`

## Available Markets
### EURO Markets

| Markets        | Description          
| ------------- |:-------------:|
| EUR-BTC      | Euro - Bitcoin Market |
| EUR-LTC      | Euro - Litecoin Market     |
| EUR-DGB | Euro - Digibyte Market      |
| EUR-DOGE | Euro - Dogecoin Market      |
| EUR-RVN | Euro - Ravencoin Market |

### BTC Markets 
| Markets        | Description          
| ------------- |:-------------:|
| BTC-LTC      | Bitcoin - Litecoin Market |
| BTC-DGB      | Bitcoin - Digibyte Market     |
| BTC-DOGE | Bitcoin - Dogecoin Market      |
| BTC-RVN | Bitcoin - Ravencoin Market      |