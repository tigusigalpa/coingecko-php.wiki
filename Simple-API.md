# Simple API

The `SimpleApi` group provides quick and straightforward methods for fetching cryptocurrency prices and a list of supported fiat currencies. It's perfect for when you need fast and simple price lookups.

## Get Coin Prices

Fetches the current price of one or more cryptocurrencies in one or more fiat currencies.

**Method:** `price()`

```php
$prices = $coingecko->simple()->price(
    ids: string|array $ids,
    vsCurrencies: string|array $vsCurrencies,
    bool $includeMarketCap = false,
    bool $include24hrVol = false,
    bool $include24hrChange = false,
    bool $includeLastUpdatedAt = false
): array;
```

**Example: Single Coin, Single Currency**

```php
$price = $coingecko->simple()->price('bitcoin', 'usd');
// Returns: ['bitcoin' => ['usd' => 68000]]
```

**Example: Multiple Coins, Multiple Currencies with Extra Data**

```php
$prices = $coingecko->simple()->price(
    ids: ['bitcoin', 'ethereum', 'cardano'],
    vsCurrencies: ['usd', 'eur', 'gbp'],
    includeMarketCap: true,
    include24hrVol: true,
    include24hrChange: true
);
```

## Get Token Prices by Contract Address

Fetches the current price of one or more tokens by their contract addresses on a specific asset platform (blockchain).

**Method:** `tokenPrice()`

```php
$tokenPrices = $coingecko->simple()->tokenPrice(
    string $assetPlatform,
    string|array $contractAddresses,
    string|array $vsCurrencies,
    bool $includeMarketCap = false,
    bool $include24hrVol = false,
    bool $include24hrChange = false,
    bool $includeLastUpdatedAt = false
): array;
```

**Example: Get UNI Token Price on Ethereum**

```php
$tokenPrice = $coingecko->simple()->tokenPrice(
    assetPlatform: 'ethereum',
    contractAddresses: '0x1f9840a85d5af5bf1d1762f925bdaddc4201f984', // UNI token
    vsCurrencies: 'usd',
    includeMarketCap: true
);
```

## Get Supported Fiat Currencies

Fetches a list of all supported fiat currencies that can be used as the `vs_currency` parameter.

**Method:** `supportedVsCurrencies()`

```php
$currencies = $coingecko->simple()->supportedVsCurrencies();
// Returns: ['usd', 'eur', 'gbp', 'jpy', ...]
```
