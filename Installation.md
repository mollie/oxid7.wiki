
- [Mollie Account](#Mollie-Account)
- [Install Plugin](#Install-Plugin)
- [Finalizing Steps](#Finalizing-Steps)



### 1. Mollie Account

First you need your own Mollie Account.

Go to [Mollie](https://www.mollie.com/signup/) to create your account.



### 2. Install Plugin
#### Composer Installation
1.  Connect to your webserver via SSH and navigate to the base folder of your OXID eShop (where the composer.json is located)
2.  Install the plugin via the following command
> composer require mollie/mollie-oxid7


### 3. Finalizing Steps
It's time to configure your plugin to make it work in your shop.

The plugin will create OXID payment methods that can be used like any other payment methods.

To add these methods, just activate the module in then OXID Backend.

Please see our section on [plugin configuration](Plugin-Configuration) to get more out of the plugin
and adjust it to fit your business.


Thank you for being a part of Mollie!

