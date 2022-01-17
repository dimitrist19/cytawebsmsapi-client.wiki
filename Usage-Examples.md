## Simple usage example
Include the client

```php
require 'CLIENT_LOCATION/cytawebsmsapi-client/client/client.php';
```

Call the cytawebsms_create_request function and define recipients(array) & message(string)
```php
cytawebsms_create_request($recipients, $message);
```

The client will return an array in this format e.g. success example
```php
array(
        "api_success" => true,
        "status_message" => "Send Sms success",
        "status_code" => "0",
        "lot" => "XXXXXXXXXX"
);
```

***


More examples coming soon...