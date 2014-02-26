**cms**: Joomla (JoomShopping) компонент Quickcheckout (быстрая корзина)

### Добавлен код
директория /сайт/public_html/components/com_jshopping/templates/сайт/checkout
файл quick.php
Добавляется в том участке кода, в котором необходим визуальный вывод способа доставки.

![](http://i.imgur.com/3RFUHGQ.png)

```html
<div style="text-align: left; margin-top: 35px;"><label style="border: 2px solid pink; padding: 5px; margin-top: 5px; font-weight: bold;" data-mswidget-open><input type="radio" name="delivery" id="ms_delivery"><?php $name =  'Доставка MultiShip'; echo iconv('windows-1251', 'UTF-8', $name); ?></label></div>
<div id="delivery_description" style="margin-top: 10px; font-weight: bold;"></div>
```

Далее в этом же файле добавляем скрипты:

```html

<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal" style="text-align: left !important;"></div>


<script charset="utf-8" type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script charset="utf-8" src="https://multiship.ru/widget/loader?resource_id=ХХХХ&sid=ХХХ&key=XXXXXXXXXXXXXXXXXX"></script>  

```


```php

<?php
$rub = 'Руб';
$rub = iconv('windows-1251', 'UTF-8', $rub);

$ms_shipping_data = array();
$ms_products = array();

$ms_cart = unserialize($_SESSION['__default']['cart']);

$ms_shipping_data['total_cost'] =  $ms_cart->price_product;
$ms_shipping_data['total_items'] = $ms_cart->count_product;
$ms_shipping_data['currency'] = $rub;

foreach($ms_cart->products as $product){
	
	$total_price_of_pack = $product['price']*$product['quantity'];
	$total_weight_of_pack = $product['weight']*$product['quantity'];
	

	$ms_products[] = array('total_price_of_pack' => $total_price_of_pack, 'total_weight_of_pack' => $total_weight_of_pack,
	'item_weight' => $product['weight'], 'quantity' => $product['quantity'], 'item_name' => $product['product_name'], 'item_cost' => $product['price']);

}

$js_ms_cart = json_encode($ms_cart);
$ms_products = json_encode($ms_products);
$ms_shipping_data = json_encode($ms_shipping_data);
print "<script> var data_ms = $js_ms_cart </script>";
print "<script> var ms_shipping_data = $ms_shipping_data </script>";
print "<script> var ms_products = $ms_products </script>";
?>

```

```html
<script charset="utf-8" type="text/javascript">
    mswidget.ready(function(){
	
	function getTotalParams(){
        var totalQuantity = 0;
        var cost = weight = 0;
        var totalObj = {};
        $.each(ms_products, function(key, value){
            totalQuantity += value.quantity;
            cost += parseFloat(value.total_price_of_pack);
            weight += parseFloat(value.total_weight_of_pack);
        })
        totalObj = {'cost':cost, 'weight':weight, 'totalQuantity': totalQuantity};
        return totalObj;
    }
	
	ms$('label.name').last().hide();
	ms$('#ext_field_3').hide();

	 mswidget.initCartWidget({

        //получить указанный пользователем город
        'getCity': function () {
          var city = ms$('input[name=city]').val();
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
        'totalItemsQuantity': function () { return ms_shipping_data.total_items },

        //общий вес товаров в корзине
        'weight': function () { 
			var weight = getTotalParams().weight*ms_shipping_data.total_items;
			if(weight == 0) weight = 0.4*ms_shipping_data.total_items;
			return weight;
		},

        //общая стоимость товаров в корзине
        'cost': function () { return getTotalParams().cost; },

      

        //обработка автоматически определенного города
        'setCity': function (city, region) { ms$('input[name=city]').val(city + ', ' + region) },

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
		  ms$(".jshop_subtotal tr td.value")[1].outerHTML = '<td class="value">'+delivery.cost_with_rules+' '+ms_shipping_data.currency+'</td>';
		  $('#ext_field_3').val(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
		  ms$(".jshop_subtotal tr td.value")[2].outerHTML = '<td class="value">'+(ms_shipping_data.total_cost+delivery.cost_with_rules)+' '+ms_shipping_data.currency+'</td>';
            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('#ms_delivery')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });

          //добавляем в форму отсутствующие поля "Улица", "Дом", "Индекс"
          var $streetField = ms$('<div><input type="text" id="street" placeholder="улица"></div>');
          var $houseField = ms$('<div><input type="text" id="house" placeholder="дом"></div>');
          var $indexField = ms$('<div><input type="text" id="index" placeholder="индекс"></div>');
          ms$('#city').after($streetField, $houseField, $indexField);
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#ms_delivery').prop('checked', false) },

        //автодополнение
        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#ms_delivery').is(':checked') },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms$('#f_name').val() },
          'recipient_last_name': function () { return ms$('#l_name').val() },
          'recipient_phone': function () { return ms$('#phone').val() },
          'recipient_comment': function () { return ms$('#street').val() +' | '+ ms$('#order_add_info').val() },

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
            return 1;
          },

          //товарные позиции в заказе (возможные )
          //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
          'order_items': function () {

          var items = [];
          $.each(ms_products, function(key, value){
            items.push({
            'orderitem_name': value.item_name,
            'orderitem_quantity': value.quantity,
            'orderitem_cost': value.item_cost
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
        'runOrderCreation': function () { ms$('form#checkoutForm').submit() }
      })
    })
  </script>
```

Далее файлы для создания заказа.
Директория та же, файл - finish.php


```php

<?php
$ms_sess = $_SESSION['__default']['jshop_end_order_id'];
$order_id = json_encode($ms_sess);
print "<script> var order_id_ms = $order_id </script>";
?>

```

```html

<script charset="utf-8" type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script charset="utf-8" src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXX&key=ХХХХХХХХХХХХХ"></script> 

 <script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num': order_id_ms})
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


