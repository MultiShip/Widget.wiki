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
			echo $theme->fetch( 'checkout/multiship_widget.tpl.php'); //Добавили тут строку
			$theme->set('basket_html', '');
        }
```

Здесь же в этом файле можно подменить кнопку на event-кнопку виджета, находим и изменяем как ниже:

```php
if( !in_array('CHECK_OUT_GET_FINAL_CONFIRMATION', $checkout_steps[$current_stage]) ) {
         	?>
                <div align="center">
			<?php if ($_GET && isset($_GET['checkout_last_step']) && $_GET['checkout_last_step'] == 1 || $_GET['checkout_last_step'] == 2){?>

			<input data-mswidget-createorder type="button" class="button" name="formSubmit" value="<?php echo $VM_LANG->_('PHPSHOP_CHECKOUT_NEXT');?> &gt;&gt;" />
			<?}else{?>
			<input type="submit" class="button" name="formSubmit" value="<?php echo $VM_LANG->_('PHPSHOP_CHECKOUT_NEXT');?> &gt;&gt;" />
			<?}?>
</div>
<?php 
}
```

В этом же файле находим 

```php
// We have something in the Card so move on
    if ($perm->is_registered_customer($auth['user_id'])) { // user is logged in and a registered customer
	
	$basket_html .= '<form action="'. $sess->url( SECUREURL."index.php?page=".$next_page."&checkout_last_step=".$current_stage) .'" method="post" name="adminForm">  
		<input type="hidden" name="option" value="com_virtuemart" />
		<input type="hidden" name="Itemid" value="'. $Itemid .'" />
		<input type="hidden" name="user_id" value="'. $auth['user_id'] .'" />
		<input type="hidden" name="page" value="'. $next_page .'" />
		<input type="hidden" name="func" value="checkoutProcess" />
		<input type="hidden" name="zone_qty" value="'. $zone_qty .'" />
        <input type="hidden" name="ship_to_info_id" value="'. $ship_to_info_id .'" />
        <input type="hidden" name="shipping_rate_id" value="'. urlencode($shipping_rate_id) .'" />
        <input type="hidden" name="payment_method_id" value="'. $payment_method_id .'" />
		<input type="hidden" id="ms_input" name="ms_data" value="'.$_POST['ms_data'].'" /> //Добавляем строку для того, чтобы подтянуть цену (добавится скрытый инпут)
        <input type="hidden" name="checkout_last_step" value="'. $current_stage .'" />';

```

В этом же файле находим участок кода и добавляем для доставки MultiShip условие, где $_POST['ms_data'] - для скрытого поля, а standart_shipping|Доставка MultiShip|Доставка MultiShip|".$_POST['ms_data']."|15" - в целом для формирования доставки с новой ценой. Для того, чтобы узнать как формировать свою доставку, необходимо 

```php
else {


    $ship_to_info_id = vmGet( $_REQUEST, 'ship_to_info_id');
    $shipping_rate_id = urldecode(vmGet( $_REQUEST, "shipping_rate_id", null ));
	
	
	//Для Доставки Multiship
	if (preg_match("/Multiship/i", $shipping_rate_id)) {
	
		$shipping_rate_id = "standart_shipping|Доставка MultiShip|Доставка MultiShip|".$_POST['ms_data']."|15";
	}
	
	
    $payment_method_id = vmGet( $_REQUEST, 'payment_method_id');
```



