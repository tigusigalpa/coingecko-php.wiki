# Quick Start

This guide will get you up and running with the `coingecko-php` package in just a few minutes. We'll cover how to make your first API call in both a standalone PHP project and a Laravel application.

## Standalone PHP Usage

In a non-Laravel project, you can use the package by directly instantiating the `Coingecko` client.

```php
<?php

require_once __DIR__ . 
'/vendor/autoload.php';

use Tigusigalpa\Coingecko\Coingecko;

// Initialize the client (no API key is needed for the free tier)
$coingecko = new Coingecko();

// Get the current price of Bitcoin in USD
$priceData = $coingecko->simple()->price(
'bitcoin
', 
'usd
');

if (isset($priceData[
'bitcoin
'][
'usd
'])) {
    echo "The current price of Bitcoin is: $" . $priceData[
'bitcoin
'][
'usd
'];
} else {
    echo "Could not retrieve the price of Bitcoin.";
}

// Example with the Pro API
// $proClient = new Coingecko(
'your-api-key
', true);
// $proPrice = $proClient->simple()->price(
'ethereum
', 
'eur
');
```

## Laravel Usage

In a Laravel application, you can use the `Coingecko` facade or leverage dependency injection for a clean and convenient way to access the API.

### Using the Facade

The facade provides a static-like interface to the `Coingecko` client.

```php
use Tigusigalpa\Coingecko\Facades\Coingecko;

// Get the prices of multiple coins in multiple currencies
$prices = Coingecko::simple()->price(
    ids: [ 
'bitcoin
', 
'ethereum
', 
'cardano
'],
    vsCurrencies: [ 
'usd
', 
'eur
', 
'gbp
'],
    includeMarketCap: true,
    include24hrVol: true,
    include24hrChange: true
);

// The result will be an array with detailed price information
print_r($prices);
```

### Using Dependency Injection

For better testability and adherence to SOLID principles, you can inject the `Coingecko` client into your controllers or services.

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\Coingecko\Coingecko;

class CryptoDashboardController extends Controller
{
    private Coingecko $coingecko;

    public function __construct(Coingecko $coingecko)
    {
        $this->coingecko = $coingecko;
    }

    public function index()
    {
        // Get the top 10 coins by market cap
        $markets = $this->coingecko->coins()->markets(
'usd
', perPage: 10);

        return view(
'crypto.dashboard
', compact(
'markets
'));
    }
}
```

## Next Steps

Now that you have successfully made your first API call, you are ready to explore the full capabilities of the library. Dive into the **[API Reference](https://github.com/tigusigalpa/coingecko-php/wiki/API-Reference)** for a complete overview of all available methods.
