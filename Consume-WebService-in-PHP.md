# Use [SoapClient](http://php.net/manual/fr/class.soapclient.php)

```php
$directKitClient = new SoapClient("http://localhost:48921/service.asmx?wsdl", array("trace" => 1, "exception" => 0));

$resu = $client->GetPaymentForm(array(
    "wlLogin" => "society",
    "language" => "fr",
    "walletIp" => "1.1.1.1",
    "walletUa" => "ua",
    "version" => "1.8",
    "wlPass" => "123456",
    "formId" => "6"
));

```

# Use [wsdl2phpgenerator](https://github.com/wsdl2phpgenerator/wsdl2phpgenerator-cli)

Generate stubs
```
php wsdl2phpgenerator-2.5.5.phar -i http://localhost:48921/Service.asmx?wsdl -o .\directkitxml -n Directkit
php wsdl2phpgenerator-2.5.5.phar -i http://localhost:48920/Service.asmx?wsdl -o .\webkit -n Webkit
```
Then use it
```php
require __DIR__ . '/directkitxml/Service_mb_xml.php';
$directkitxml = new Service_mb_xml(array("trace" => 1, "exception" => 0), "http://localhost:48921?wsdl ");
$resu = $directkitxml->GetPaymentForm(new GetPaymentForm("society", "123456", "4", "fr", "1.1.1.1", "ua", "1.8"));
```