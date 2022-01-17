## Obtaining the API Keys
Login to MyCyta and visit https://www.cyta.com.cy/web-sms-api/. Enable the api and copy username and secret key. Then open `configuration.php` in client and enter details
```php
$websmsapi_config = array(
    "version" => "1.0",
    "username" => "ENTER_USERNAME_HERE", //Enter Cyta Web Sms Sender Username
    "apiKey" => "xxxxxxxxxxxxxxxxx", // Enter Cyta Web Sms Sender Api Key 
    "language" => "el"
);
```

## Using the client
You just need to include the client and create a request. For a sample head to [Usage Examples](https://github.com/dimitrist19/cytawebsmsapi-client/wiki/Usage-Examples)