**cms**: WebAsyst(old)ShopScript 4

### Изменения в админ. панели

1. Создать через администраторскую часть способ доставки "Доставка MultiShip".
![](http://i.imgur.com/Xo1FhWC.png)
![](http://i.imgur.com/hYZonBo.png)

Добавлен код:
1. Для выполнения php кода на некоторых страницах, необходимо включить php-тэги (файл class.viewsc.php, директория /published/SC/html/scripts/classes, строка $this->security_settings['PHP_TAGS'] = true;).
2. В файле checkout.shipping.html (страница выбора доставки) добавить:
```php
{php}
$productsPack = array();
foreach ($_SESSION['gids'] as $productID){
$product = GetProduct($productID);
$productsPack[] = array('price' => $product['Price'], 'weight' => $product['weight'], 'name' => $product['name']);
}
$productsPack = json_encode($productsPack);
$_SESSION['xPOST']['_F0F0']['forms_data']['shipping_address']['c_fields'] $_SESSION['xPOST']['_F0F0']['forms_data']['customer_info']['_custom_fields'];
$ms_shipping_data = json_encode($_SESSION['xPOST']['_F0F0']['forms_data']['shipping_address']);
printf("<script type='text/javascript'>var ms_shipping_data = ".$ms_shipping_data." </script>");
printf("<script type='text/javascript'>var ms_product = ".$productsPack." </script>");
{/php}
```php