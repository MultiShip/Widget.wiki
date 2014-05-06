**cms**: Joomla 1.5.23

### DISCLAIMER
Данная инструкция применима только в случае, если человек находится в трезвом состоянии, есть осознание того, что CMS Joomla полнейший трэш (особенно версия 1.5) и вся интеграция может полететь к чертям. 
Удачи при интеграции и я тебе не завидую, чувак. 

### Изменения в админ. панели
1. Создать новый вариант доставки в Компоненты -> Virtuemart -> Доставка
2. Создать новый тариф доставки, прикрепив к нему новую доставку (внимание! для РФ необходимо указать индекс шестизначный от 000000 до 999999). Если, при оформлении заказа и выборе нового варианта доставки возникает системная ошибка, значит необходимо исправлять тариф.

### Добавлен код:
## 1. 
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

## 2. 
Теперь, собственно, сам шаблон виджета multiship_widget.tpl.php (необходимо положить его в /www/site.ru/components/com_virtuemart/themes/default/templates/checkout)

```php

if( !defined( '_VALID_MOS' ) && !defined( '_JEXEC' ) ) die( 'Direct Access to '.basename(__FILE__).' is not allowed.' ); 


$ms_cart = json_encode($_SESSION['cart']);

$ms_products = json_encode($GLOBALS['product_info']);

//Забрать данные о юзере (адрес доставки можно найти только тут)
require_once( CLASSPATH . 'ps_user.php' );
$ms_user = new ps_user();

//Находим данные по id
$my_user = $ms_user->getUserInfo($_REQUEST['user_id']);

$shipping_data = array();

//Проходимся по адресам и забираем активный
if($my_user->record){
	foreach ($my_user->record as  $item)
	{
		if( $_REQUEST['ship_to_info_id'] == $item->user_info_id){
			$shipping_data[] = $item;
		}
	}
}

$shipping_data = json_encode($shipping_data);

//Данные об адресе и клиенте
print("<script type='text/javascript'> var ms_shipping_data = ".$shipping_data." </script>");

//Данные о товарах
print("<script type='text/javascript'>var ms_products = ".$ms_products." </script>");

//Данные о корзине (некоторые данные о товарах)
print("<script type='text/javascript'>var ms_cart = ".$ms_cart." </script>");

$rub_title = 'руб.';

$rub_title = iconv('windows-1251', 'UTF-8', $rub_title);

$rub_title = json_encode($rub_title);
print("<script type='text/javascript'>var rub_title = ".$rub_title." </script>");

$cost_title = 'Стоимость';

$cost_title = iconv('windows-1251', 'UTF-8', $cost_title);

$cost_title = json_encode($cost_title);
print("<script type='text/javascript'>var cost_title = ".$cost_title." </script>");

```

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
 <script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXXX&key=XXXXXXXXXXXXXXXXXXXXXXXXX"></script> 
 
<div id="mswidget" class="ms-widget-modal"></div>
<div id="ms_errors" ></div>

 <script type="text/javascript">
    mswidget.ready(function(){
	
	ms$(".sectiontableentry1:contains('"+cost_title+"')").hide();
	
		
	function formArray(){
        var weight = cost = quantity = 0;
		
		var msNewArray = [];
		
		ms$.each(ms_cart, function(key, value){		
		var newVar = [];
			if( typeof ms_products[value.product_id] != 'undefined'){
				newVar.product_name = ms_products[value.product_id].product_name;
				newVar.price = ms_products[value.product_id].price.product_price;
				newVar.weight = ms_products[value.product_id].weight;
				newVar.quantity = value.quantity;
				
				msNewArray.push(newVar);
			}
		});
		return msNewArray;
    }
	
	function getParams(){
		var totalParams = {};	
		var weight = cost = quantity = 0;
		ms$.each(formArray(), function(k, v){
			v.price = (v.price)*(v.quantity);
			weight += parseFloat(v.weight);
			cost += parseInt(v.price);
			quantity += parseInt(v.quantity);
		});
		totalParams = {'weight':weight, 'cost':cost, 'quantity':quantity};
		console.log(totalParams);
		return totalParams;
	}
	
	ms$('#shipping_rate_id_ss_15').attr('data-mswidget-open', '');
	ms$('h4').after('<div style="color: red; font-size: 15px;" id="delivery_description"></div>');
	ms$(".sectiontableentry2:has(input#shipping_rate_id_ss_15) td:contains('0')").attr('ms_data_cost', 'cost');

      mswidget.initCartWidget({

        //получить указанный пользователем город
         'getCity': function () {
          var city = ms_shipping_data[0].city;
          if (city) {
            return {value: ms_shipping_data[0].city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return getParams().quantity; },

        //общий вес товаров в корзине
        'weight': function () { return getParams().weight; },

        //общая стоимость товаров в корзине
        'cost': function () { return getParams().cost; },

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
			ms$('td[ms_data_cost]').text(delivery.cost_with_rules+' '+rub_title).css('color', 'red');
            ms$('#delivery_description').text(' '+mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			ms$('#shipping_rate_id_ss_15').prop('checked', true);
			ms$('#ms_input').val(delivery.cost_with_rules);
			
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="shipping_rate_id"]', function () {
            if (ms$(this).not('#shipping_rate_id_ss_15')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#shipping_rate_id_ss_15').prop('checked', false) },

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#shipping_rate_id_ss_15').is(':checked') },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms_shipping_data[0].first_name; },
          'recipient_last_name': function () { return ms_shipping_data[0].last_name; },
          'recipient_phone': function () { return ms_shipping_data[0].phone_2; },
		  'recipient_comment': function () { return ms_shipping_data[0].address_1; },
		  'recipient_email': function () { return ms_shipping_data[0].user_email; },
		  'deliverypoint_index': function () { return ms_shipping_data[0].zip; },
          
          //товарные позиции в заказе (возможные )
          //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
          'order_items': function () {
          var items = [];
          ms$.each(formArray(), function(key, value){
            items.push({
            'orderitem_name': value.product_name,
            'orderitem_quantity': value.quantity,
            'orderitem_cost': value.price
          });
         })       
          return items;
          }
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('form[name=adminForm]').submit() }
      })
    })
  </script>
```

## 3. 
Учтем способ оплаты, который находится на следующем шаге оформления заказа
файл: get_payment_method.tpl.php
директория: /www/site.ru/components/com_virtuemart/themes/default/templates/checkout

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXXX&key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"></script> 

 <div id="ms_errors" ></div>
 
 <script type="text/javascript">
    mswidget.ready(function(){
	
	ms$(".sectiontableentry1:contains('Стоимость')").hide();
	
      mswidget.initCartWidget({

        'createOrderFlag': function () { return true },
		'validateDelivery': false,

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$("input[name=payment_method_id]").last().is(':checked')) {
              orderPaymentMethod = PREPAID;
            } else {
              orderPaymentMethod = CASH;
            }
            return orderPaymentMethod
          },
        },
		'errorsEl': 'ms_errors',
        'runOrderCreation': function () { ms$('form[name=adminForm]').submit() }
      })
    })
  </script>
 
```

## 4.
Завершающий этап оформления заказа.
файл: checkout.thankyou.tpl.php
директория: /www/site.ru/components/com_virtuemart/themes/default/templates/pages

```php
$order_id = json_encode(rand(1000, 100000)); 
print("<script type='text/javascript'>var ms_order = ".$order_id." </script>");
```

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXXX&key=XXXXXXXXXXXXXXXXXXXXXXXXXXXX"></script> 
 <script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num': ms_order})
              .done(function (data) {
                if (data.status == 'ok') {
                  console.log('Заказ создан успешно. ', data)
                } else {
                  //при правильной интеграции, на этом этапе ошибки быть не должно, так как вся валидация
                  //происходит на этапе вызова createOrder, и здесь в cookie уже валидные данные
                  console.log('При создании заказа были ошибки.', data)
                }
              });
        }
      })
    })
  </script>
```

