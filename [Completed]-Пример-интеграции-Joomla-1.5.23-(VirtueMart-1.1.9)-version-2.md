**cms**: Joomla 1.5.23

### Изменения в админ. панели
1. Создать новый вариант доставки в Компоненты -> Virtuemart -> Доставка
2. Создать новый тариф доставки, прикрепив к нему новую доставку (внимание! для РФ необходимо указать индекс шестизначный от 000000 до 999999). Если, при оформлении заказа и выборе нового варианта доставки возникает системная ошибка, значит необходимо исправлять тариф.

### Добавлен код:
/www/site.ru/administrator/components/com_virtuemart/html файл checkout.index.php 
добавляем подключение своего шаблона, который будет называться multiship_widget.tpl.php
находим и добавляем:

```php
// CHECK_OUT_GET_SHIPPING_METHOD
        // Let the user pick a shipping method
        if( in_array('CHECK_OUT_GET_SHIPPING_METHOD', $checkout_steps[$current_stage]) ) {   
        	echo '<a name="CHECK_OUT_GET_SHIPPING_METHOD"></a>';
        	echo $theme->fetch( 'checkout/get_shipping_method.tpl.php');
			**echo $theme->fetch( 'checkout/multiship_widget.tpl.php');**
			$theme->set('basket_html', '');
        }
```