**cms**: WebAsyst(old)ShopScript 4

### Изменения в админ. панели

1. Создать через администраторскую часть способ доставки "Доставка MultiShip".
![](http://i.imgur.com/Xo1FhWC.png)
![](http://i.imgur.com/hYZonBo.png)

### Добавлен код:
1. Для выполнения php кода на некоторых страницах, необходимо включить php-тэги (файл class.viewsc.php, директория /published/SC/html/scripts/classes, строка $this->security_settings['PHP_TAGS'] = true;).
2. **В файле checkout.shipping.html** директория /published/SC/html/scripts/templates/frontend (страница выбора доставки) добавить:

```php
{php}

$productsPack = array(); //общий массив товаров в корзине (кроме кол-ва)
$weight = 0; //вес
$quantity = 0; //количество
$measures = ''; //габариты

$cartContent = cartGetCartContent(); //содержимое корзины (кол-во и т.д.)



if(isset ($_SESSION['gids']) && !empty($_SESSION['gids']) ){

foreach ($_SESSION['gids'] as $productID){
$product = GetProduct($productID);

foreach($cartContent['cart_content'] as $cartItem){


    if($product['productID'] == $cartItem['productID'])
    {
		$count_weight = $cartItem['weight'];
        $quantity = $cartItem['quantity'];
    }
}

foreach($product['option_values'] as $optionVal){
    if($optionVal['name'] == 'упаковка вес кг'){
        $weight = $optionVal['value'];
    }
    if($optionVal['name'] == 'упаковка габариты см'){
        $measures = $optionVal['value'];
    }
}
$weight = $count_weight*$quantity/1000; //сразу считаем общий вес по одной позиции
$productsPack[] = array('price' => $product['Price'], 'weight' => $weight, 
'name' => $product['name'], 'measures' => $measures, 
'quantity' => $quantity, 'totalPrice' => $product['Price']*$quantity);
}
$_SESSION['xPOST']['_F0F0']['forms_data']['shipping_address']['c_fields'] = $_SESSION['xPOST']['_F0F0']['forms_data']['customer_info']['_custom_fields'];
$ms_shipping_data = $_SESSION['xPOST']['_F0F0']['forms_data']['shipping_address'];
}

else{

foreach ($cartContent['cart_content'] as $productItem){
	$productsPack[] = array('price' => $productItem['costUC'], 'weight' => $productItem['weight']/1000, 
'name' => $productItem['name'], 'measures' => $measures, 
'quantity' => $productItem['quantity'], 'totalPrice' => $productItem['costUC']*$productItem['quantity']);
}
$_SESSION['xPOST']['_F0F0']['forms_data']['shipping_address']['c_fields'] = $_SESSION['xPOST']['_F0F0']['forms_data']['customer_info']['_custom_fields'];
$data_session = $_SESSION['xPOST']['_F0F0']['forms_data']['customer_info'];
$ms_shipping_data = array('');
}


$ms_shipping_data = json_encode($ms_shipping_data);
$productsPack = json_encode($productsPack);
printf("<script type='text/javascript'>var ms_shipping_data = ".$ms_shipping_data." </script>");
printf("<script type='text/javascript'>var ms_product = ".$productsPack." </script>");
{/php}
```

```html
<div id="ms_errors"></div>	
<div id="mswidget" class="ms-widget-modal"></div>
	<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXX&key=XXXXXXXXXXXXXXXXXXXXXXXXXXX"></script> 
{literal}	
	<script>
	$(document).ready(function(){
	$("form[name=MainForm] tr label:contains('Доставка MultiShip')").attr('data-mswidget-open', '');
	$("#shipping-method-11").click( function(){
		if( $(this).is(':checked') ){
			$("form[name=MainForm] tr label:contains('Доставка MultiShip')").click();
		}
	});
	var element = $("form[name=MainForm] tr:contains('Доставка MultiShip') td:eq(2) strong");
	$(element).append("<span id='delivery_data'></span>");
	});
	
  mswidget.ready(function(){
  function getTotalParams(){
		var totalQuantity = 0;
		var cost = weight = 0;
		var totalObj = {};
		$.each(ms_product, function(key, value){
			totalQuantity += value.quantity;
			cost += parseFloat(value.price);
			weight += parseFloat(value.weight);
		})
		totalObj = {'cost':cost, 'weight':weight, 'totalQuantity': totalQuantity};
		return totalObj;
	}
	
    mswidget.initCartWidget({
	
      //city
      'getCity': function () {
        var city = ms_shipping_data.city;
        if (city) {
          return {value: city};
        } else {
          return false;
        }
      },

      //id элемента-контейнера
      'el': 'mswidget',

      //габариты 1 единицы усредненного товара
      'length': 10,
      'width': 10,
      'height': 10,

      //общее количество товаров в корзине
      'totalItemsQuantity': function () { return getTotalParams().totalQuantity; },

      //общий вес товаров в корзине
      'weight': function () { return getTotalParams().weight; },

      //общая стоимость товаров в корзине
      'cost': function () { return getTotalParams().cost; },
	  
	  'itemsDimensions': function () {
	  var totMeasures = [];
	  $.each(ms_product, function(key, val){
		var cuts = val.measures.split('*');
		cuts[3] = val.quantity;
        var makeNum = cuts.map(function (x) {
			if (isNaN(x) && x.indexOf(',') > -1 ){
			x = x.replace(/[,]+/g, '.');
			}
            return parseFloat(x);
        });
		
		totMeasures.push(makeNum);
	  })   	  
	  console.log(totMeasures);
	  return totMeasures;
	  },

      //обработка автоматически определенного города
      'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

      //обработка смены варианта доставки
      'onDeliveryChange': function (delivery) {
        //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
        //очищаем описание
        if (delivery) {
          var description = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
		  $('#delivery_data').text(': '+description);
          mswidget.cartWidget.close();
        } else {
          ms$('#delivery_description').text('');
        }
      },

      //завершение загрузки корзинного виджета
      'onLoad': function () {
        //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
        //в виджете
        ms$(document).on('click', 'input:radio[name="shippingMethodID"]', function () {
          if (ms$(this).not('#shipping-method-11')) {
            mswidget.cartWidget.setDeliveryVariant(null);
          }
        });
      },

      //снятие выбора с варианта доставки Multiship (настроенного в CMS)
      'unSelectMsVariant': function () { ms$('#shipping-method-11').prop('checked', false) },

      //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
      'createOrderFlag': function () { return ms$('#shipping-method-11').is(':checked') },

      //необходимые для создания заказа поля
      //возможно указывать и другие поля, см. объект Order в MultiShip SDK
      'order': {
        //имя, фамилия, телефон, улица, дом, индекс
        'recipient_first_name': function () { return ms_shipping_data.first_name; },
        'recipient_last_name': function () { return ms_shipping_data.last_name; },
        'recipient_phone': function () { return ms_shipping_data.c_fields[1].replace(/[^\d.]/g, ""); },
		'recipient_comment': function () { return ms_shipping_data.address; },
		

        //выбранный метод оплаты
        'order_payment_method': function () {
          var CASH = 1,
              PREPAID = 3;
          var orderPaymentMethod;
          if (ms$('#payment_cash').is(':checked')) {
            orderPaymentMethod = CASH;
          } else {
            orderPaymentMethod = PREPAID;
          }
          return 1
        },

        //товарные позиции в заказе (возможные )
        //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
        'order_items': function () {
		
          var items = [];
		  $.each(ms_product, function(key, value){
			items.push({
            'orderitem_name': value.name,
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
      'runOrderCreation': function () { ms$('form[name=MainForm]').submit() }
    })
  })
</script>
{/literal}
```


Замена кнопки стандартной на кнопку виджета
```html
<input type="submit" name="continue_button" class="checkout_buttons" value="{'checkout_next_step'|transcape}" style="display:none" >
		<input type="button" value="{'checkout_next_step'|transcape}" data-mswidget-createorder name="continue_button" class="checkout_buttons">
```

3. Далее переходим к файлу - страница успешного заказа
**checkout.success.html** директории /published/SC/html/scripts/templates/frontend

```php
{php}
$order_id = $_SESSION['newoid'];
$order_id = json_encode($order_id);
printf("<script type='text/javascript'>var order_id = ".$order_id." </script>");
{/php}
```

```html
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXX&key=XXXXXXXXXXXXXXXXXXXXXXXXXXXXX"></script> 
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
      //завершение загрузки корзинного виджета
      'onLoad': function () {
        //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
        //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
        mswidget.cartWidget.order.confirmOrder({'order_num': order_id})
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
{/literal}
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

