# Contract API

The `ContractApi` group allows you to fetch data for tokens based on their contract addresses on various blockchain platforms.

## Get Token Data by Contract Address

Fetches comprehensive data for a token, including its ID, symbol, name, and asset platform.

**Method:** `coin()`

```php
$tokenData = $coingecko->contract()->coin(string $assetPlatform, string $contractAddress): array;
```

**Example: Get UNI Token Data**

```php
$uniData = $coingecko->contract()->coin(
    assetPlatform: 'ethereum',
    contractAddress: '0x1f9840a85d5af5bf1d1762f925bdaddc4201f984' // UNI token
);
```

## Get Token Market Chart

Fetches the market chart data (price, market cap, and volume) for a token by its contract address.

**Method:** `marketChart()`

```php
$chartData = $coingecko->contract()->marketChart(
    string $assetPlatform,
    string $contractAddress,
    string $vsCurrency,
    int|string $days
): array;
```

**Example: Get 30-Day Chart for UNI Token**

```php
$uniChart = $coingecko->contract()->marketChart(
    assetPlatform: 'ethereum',
    contractAddress: '0x1f9840a85d5af5bf1d1762f925bdaddc4201f984',
    vsCurrency: 'usd',
    days: 30
);
```

## Get Token Market Chart for a Date Range

Fetches the market chart data for a token within a specific date range.

**Method:** `marketChartRange()`

```php
$chartRange = $coingecko->contract()->marketChartRange(
    string $assetPlatform,
    string $contractAddress,
    string $vsCurrency,
    int $from,
    int $to
): array;
```
