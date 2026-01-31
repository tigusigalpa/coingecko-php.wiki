# Installation

Installing the `coingecko-php` package is straightforward with Composer. This guide will walk you through the process for both standalone PHP projects and Laravel applications.

## Requirements

Before you begin, ensure your environment meets the following requirements:

*   PHP 8.0 or higher
*   [Composer](https://getcomposer.org/)
*   Guzzle HTTP client 7.x (will be installed automatically)
*   Laravel 9.x, 10.x, or 11.x (for Laravel integration)

## Composer Installation

To install the package, open your terminal and run the following command in your project directory:

```shell
composer require tigusigalpa/coingecko-php
```

This will download the package and its dependencies, and configure the autoloader.

## Laravel Setup

If you are using Laravel, the package provides additional features for seamless integration.

### Service Provider

The package will automatically register its service provider, so you don't need to add it to your `config/app.php` file.

### Publish Configuration

To customize the package's configuration, publish the configuration file using the following Artisan command:

```shell
php artisan vendor:publish --tag=coingecko-config
```

This will create a `config/coingecko.php` file in your project, where you can configure your API key and other settings.

## Next Steps

Now that you have installed the package, you are ready to configure it for your specific needs. Please proceed to the **[Configuration](https://github.com/tigusigalpa/coingecko-php/wiki/Configuration)** page for detailed instructions.
