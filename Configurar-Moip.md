#### Criar aplicativo do Moip

``` php
require_once "../path/to/vendor/autoload.php";

use Payment\Moip;

$config = [
    "token" => {MOIP_TOKEN},
    "key" => {MOIP_KEY}
];

$moip = new Moip($config);

$appData = [ 
    "name"=> "App name",
    "description"=> "App description",
    "site"=> "http://example.com",
    "redirectUri"=> "http://example.com/redirect/"  
];

$app = $moip->createApp($appData);
```

#### Gerar oAuth do seller (vendedor)

``` php
require_once '../vendor/autoload.php';

use Payment\Moip;

$moip = new Moip();

$data = [
    "appId" => {APP_ID},
    "redirectUri" => "http://example.com/redirect/"
];

$auth = $moip->getAuthUrl($data);
```
