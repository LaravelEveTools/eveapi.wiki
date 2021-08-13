# Installation & Configuration

To install the package, use require it in your composer.json, or cli.

`composer require laravelevetools/eve-api`

Next your will need to publish the esi config file.

`php artisan vendor:publish --tag=eveapi`

Finally, you will need to update your .env file.

The following Variables are required:

* EVE_CLIENT_ID
* EVE_CLIENT_SECRET
* EVE_CALLBACK_URL

These can be created in the [EVE Online Developer Portal](https://developers.eveonline.com/)

Optional Configurations are:
* EVE_ESI_SCHEME - default: 'https',
* EVE_ESI_HOST   - default: 'esi.evetech.net'
* EVE_ESI_PORT   - default: 443
* EVE_ESI_DATASOURCE - default: 'tranquility'


