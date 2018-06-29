## Configurar Moip

``` php
require_once "../path/to/vendor/autoload.php";

use Payment\Moip;

$config = [
    'token' => {MOIP_TOKEN},
    'key' => {MOIP_KEY}
];

$moip = new Moip($config);
echo $skeleton->echoPhrase('Hello, League!');
```
