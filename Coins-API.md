# Coins API

The `CoinsApi` group provides a comprehensive set of methods for accessing detailed coin information, market data, and historical charts.

## List All Coins

Fetches a list of all supported coins with their IDs, symbols, and names.

**Method:** `list()`

```php
$coinsList = $coingecko->coins()->list(bool $includePlatform = false): array;
```

**Example**

```php
// Get a simple list of all coins
$coins = $coingecko->coins()->list();

// Include platform information (contract addresses)
$coinsWithPlatforms = $coingecko->coins()->list(includePlatform: true);
```

## Get Coins Market Data

Fetches market data for multiple coins, including price, market cap, volume, and more.

**Method:** `markets()`

```php
$markets = $coingecko->coins()->markets(
    string $vsCurrency = 'usd',
    ?array $ids = null,
    ?string $category = null,
    ?string $order = null,
    ?int $perPage = null,
    ?int $page = null,
    bool $sparkline = false,
    ?string $priceChangePercentage = null
): array;
```

**Example: Top 100 Coins by Market Cap**

```php
$topCoins = $coingecko->coins()->markets(
    vsCurrency: 'usd',
    order: 'market_cap_desc',
    perPage: 100,
    page: 1,
    sparkline: true,
    priceChangePercentage: '1h,24h,7d'
);
```

## Get Detailed Coin Data

Fetches comprehensive data for a single coin.

**Method:** `coin()`

```php
$coinData = $coingecko->coins()->coin(
    string $id,
    bool $localization = true,
    bool $tickers = true,
    bool $marketData = true,
    bool $communityData = true,
    bool $developerData = true,
    bool $sparkline = false
): array;
```

**Example**

```php
$bitcoinData = $coingecko->coins()->coin('bitcoin');
```

## Get Coin Tickers

Fetches the market tickers for a specific coin from various exchanges.

**Method:** `tickers()`

```php
$tickers = $coingecko->coins()->tickers(string $id, ?array $exchangeIds = null): array;
```

## Get Historical Data

Fetches the historical market data for a coin at a specific date.

**Method:** `history()`

```php
$historicalData = $coingecko->coins()->history(string $id, string $date): array;
```

**Example**

```php
$btcHistory = $coingecko->coins()->history('bitcoin', '30-12-2023'); // Date in DD-MM-YYYY format
```

## Get Market Chart Data

Fetches the market chart data (price, market cap, and volume) for a coin over a given period.

**Method:** `marketChart()`

```php
$chartData = $coingecko->coins()->marketChart(string $id, string $vsCurrency, int|string $days, ?string $interval = null): array;
```

**Example**

```php
$btcChart = $coingecko->coins()->marketChart('bitcoin', 'usd', 30, 'daily');
```

## Get Market Chart Data for a Date Range

Fetches market chart data within a specific date range.

**Method:** `marketChartRange()`

```php
$chartRange = $coingecko->coins()->marketChartRange(string $id, string $vsCurrency, int $from, int $to): array;
```

## Get OHLC Data

Fetches the OHLC (Open, High, Low, Close) data for a coin.

**Method:** `ohlc()`

```php
$ohlcData = $coingecko->coins()->ohlc(string $id, string $vsCurrency, int|string $days): array;
```
