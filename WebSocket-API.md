# WebSocket API

The `coingecko-php` library provides support for the CoinGecko WebSocket API (currently in Beta), allowing you to subscribe to real-time data streams. This is ideal for applications that require instant updates on prices and on-chain events.

**Note:** The WebSocket API is a feature of the CoinGecko Pro API and requires an API key.

## Get WebSocket URL

To connect to the WebSocket server, you first need to get the connection URL.

**Method:** `getWebSocketUrl()`

```php
$wsUrl = $coingecko->webSocket()->getWebSocketUrl();
// Returns: wss://ws-pro.coingecko.com/v1
```

## Creating Subscriptions

The library provides helper methods to create the JSON-formatted subscription messages that you need to send to the WebSocket server. You will need to use a separate WebSocket client library (like `ratchet/pawl`) to handle the connection and send these messages.

### Create Simple Price Subscription

Subscribes to real-time price updates for one or more coins.

**Method:** `createSimplePriceSubscription()`

```php
$subscription = $coingecko->webSocket()->createSimplePriceSubscription(
    coinIds: [ 
'bitcoin
', 
'ethereum
'],
    vsCurrencies: [ 
'usd
', 
'eur
']
);

// Send this JSON-encoded string through your WebSocket connection
$wsConnection->send(json_encode($subscription));
```

### Create On-Chain Token Price Subscription

Subscribes to real-time price updates for tokens on a specific blockchain.

**Method:** `createOnchainSimpleTokenPriceSubscription()`

```php
$subscription = $coingecko->webSocket()->createOnchainSimpleTokenPriceSubscription(
    network: 
'eth
',
    addresses: [ 
'0x1f9840a85d5af5bf1d1762f925bdaddc4201f984
'],
    vsCurrencies: [ 
'usd
']
);
```

### Create On-Chain Trade Subscription

Subscribes to real-time trades for a specific liquidity pool.

**Method:** `createOnchainTradeSubscription()`

```php
$subscription = $coingecko->webSocket()->createOnchainTradeSubscription(
    network: 
'eth
',
    poolAddress: 
'0x...
'
);
```

### Create On-Chain OHLCV Subscription

Subscribes to real-time OHLCV (candlestick) data for a liquidity pool.

**Method:** `createOnchainOhlcvSubscription()`

```php
$subscription = $coingecko->webSocket()->createOnchainOhlcvSubscription(
    network: 
'eth
',
    poolAddress: 
'0x...
',
    timeframe: 
'1m
' // 1m, 5m, 15m, 1h, 4h, 1d
);
```

## Unsubscribing and Ping

The library also provides methods for creating unsubscribe and ping messages.

```php
// Unsubscribe from a channel
$unsubscribeMessage = $coingecko->webSocket()->createUnsubscribeMessage(
'cg_simple_price
');

// Create a ping message to keep the connection alive
$pingMessage = $coingecko->webSocket()->createPingMessage();
```
