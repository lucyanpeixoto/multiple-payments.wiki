``` php
require_once '../vendor/autoload.php';

use Payment\Payment;
use Payment\Moip;
use Payment\Exceptions\InvalidArgumentException;
use Payment\Exceptions\RequiredArgumentException;

$uniqueId = {UNIQUED_ID}
$items = json_decode(file_get_contents('data/items.json'), true);
$receiver = json_decode(file_get_contents('data/receiver.json'), true);
$customer = json_decode(file_get_contents('data/customer.json'), true);
$paymentData = json_decode(file_get_contents('data/payment-data.json'), true);

try {
    $payment = new Payment(new Moip(['access_token' => {ACCESS_TOKEN}]));    
    $payment->create();
    $payment->addUniqueId($uniqueId);
    $payment->addCustomer($customer);
    $payment->addItems($items);
    $payment->addItem('Item test', 100.00);
    $payment->addPaymentMethod(Payment::BOLETO, $paymentData);
    $payment->addReceiver($receiver);
    $response = $payment->send();
}catch (InvalidArgumentException $e) {
    die($e->getMessage());
}catch (RequiredArgumentException $e) {
    die($e->getMessage());
}
```