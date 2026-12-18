# laravel-aws-marketplace

A Laravel 11 package that handles **AWS Marketplace SaaS fulfillment**: when a buyer subscribes to your product on AWS Marketplace and is redirected to your site, it turns the registration token into a customer and records what they are entitled to.

I built it while listing several Laravel SaaS products on AWS Marketplace, so the integration could be dropped into each one instead of being rewritten.

## What it does

1. Registers `POST /api/aws/resolve`, the fulfillment URL AWS redirects buyers to with an `x-amzn-marketplace-token`.
2. Calls the **Marketplace Metering Service** `ResolveCustomer` API to turn the token into a customer identifier and product code.
3. Calls the **Marketplace Entitlement Service** `GetEntitlements` API to read the buyer's subscription dimensions and quantities.
4. Stores the customer and one subscription row per entitlement (`aws_customers`, `aws_subscriptions`), rejects duplicate registrations, then sends the buyer to your registration page with their customer ID.

## Structure

```
src/
  MeteringService.php        ResolveCustomer
  EntitlementService.php     GetEntitlements
  Controllers/               the fulfillment endpoint
  Models/                    AwsCustomer, AwsSubscription
  Providers/                 service providers, auto-discovered by Laravel
  database/migrations/       customers and subscriptions tables
  config/config.php          the plan model and name column to map dimensions to
```

## Installing

Add the repository to your app's `composer.json`, then require the package:

```json
"repositories": [{ "type": "vcs", "url": "https://github.com/Shei254/laravel-aws-marketplace" }]
```

```sh
composer require shei/aws-marketplace-tools
php artisan vendor:publish --tag=config     # writes config/awsPackage.php
php artisan migrate
```

AWS credentials and region come from the standard AWS SDK for PHP configuration (environment variables or an instance role).

**Stack:** PHP 8, Laravel 11, AWS SDK for PHP v3.
