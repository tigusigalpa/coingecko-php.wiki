# Configuration

Configuring the `coingecko-php` client is simple and flexible. You can set it up for a standalone PHP project or integrate it seamlessly with Laravel.

## Standalone PHP Configuration

For standalone PHP projects, you can instantiate the `Coingecko` client directly. The constructor accepts your API key and a boolean to indicate if you are using the Pro API.

```php
use Tigusigalpa\Coingecko\Coingecko;

// For the free API (no API key needed)
$coingecko = new Coingecko();

// For the Pro API
$apiKey = 'your-coingecko-api-key';
$coingeckoPro = new Coingecko($apiKey, true);
```

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `apiKey` | `?string` | `null` | Your CoinGecko API key (required for Pro API). |
| `isPro` | `bool` | `false` | Set to `true` to use the Pro API endpoints. |

## Laravel Configuration

For Laravel applications, the recommended approach is to use the provided configuration file and environment variables.

### 1. Publish the Configuration File

First, publish the package's configuration file using the following Artisan command:

```shell
php artisan vendor:publish --tag=coingecko-config
```

This will create a `config/coingecko.php` file. This file reads the configuration values from your `.env` file.

### 2. Set Environment Variables

Next, add your CoinGecko API credentials to your `.env` file.

```dotenv
COINGECKO_API_KEY=your-api-key-here
COINGECKO_IS_PRO=false
```

*   **`COINGECKO_API_KEY`**: Your API key from CoinGecko. This is optional for the free tier but required for the Pro API.
*   **`COINGECKO_IS_PRO`**: Set this to `true` if you have a Pro API subscription to use the pro endpoints (`https://pro-api.coingecko.com`).

When you use the `Coingecko` facade or inject the client via the service container, it will be automatically configured with these settings.

## Next Steps

With the client configured, you are now ready to start making API calls. Head over to the **[Quick Start](https://github.com/tigusigalpa/coingecko-php/wiki/Quick-Start)** guide for a hands-on example.
