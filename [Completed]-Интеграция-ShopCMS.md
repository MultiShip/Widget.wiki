**cms**: ShopCMS Для НЕ зарегистрированных пользователей

### Изменения в админ. панели

Создать через администраторскую часть способ доставки "Доставка MultiShip".
![](http://i.imgur.com/cxPTUMN.png)
![](http://i.imgur.com/unL7g2V.png)

### Добавлен код:
директория /site/public_html/core/tpl/user/site
файл order2_shipping_quick.tpl.html

```php
{php}
$productsPack = array(); //общий массив товаров в корзине (кроме кол-ва)
$weight = 0; //вес
$itemCost = 0; //стоимость единицы товара
$totalCost = 0; //общая стоимость одного наименования товаров
$quantity = 0; //количество
$measures = ''; //габариты
$name = ''; //название товара
$shipping_data = array();

$cartContent = cartGetCartContent(); //содержимое корзины (кол-во и т.д.)

$ms_defined = get_defined_vars();

foreach($cartContent['cart_content'] as $cartItem){
	$itemCost = $cartItem['costUC'];
    $quantity = $cartItem['quantity'];
	$totalCost = $cartItem['costUC']*$cartItem['quantity'];
	$name = iconv('windows-1251', 'UTF-8', $cartItem['name']);
	
$productsPack[] = array('quantity' => $quantity, 'itemCost' => $itemCost, 'totalCost' => $totalCost, 'name' => $name);
}
$shipping_data['total_cost'] = $cartContent['total_price'];
$shipping_data['phone'] = $_SESSION['additional_field_1'];
$shipping_data['first_name'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_first_name']);
$shipping_data['last_name'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_last_name']);
$shipping_data['city'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_city']);
$shipping_data['address'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_address']);

$productsPack = json_encode($productsPack);
$shipping_data = json_encode($shipping_data);

printf("<script type='text/javascript'>var ms_shipping_data = ".$shipping_data." </script>");
printf("<script type='text/javascript'>var ms_product = ".$productsPack." </script>");

{/php}
```

директория /site/public_html/core/tpl/user/site
файл order2_shipping_quick.tpl.html

для 
order2_shipping.tpl.html также

```html
<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal"></div>

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=XXX&sid=XXX&key=XXXXXXXX"></script>  
{literal}
  <script type="text/javascript">
    
    mswidget.ready(function(){
	
	 function getTotalParams(){
        var totalQuantity = 0;
        var totalObj = {};
        ms$.each(ms_product, function(key, value){
            totalQuantity += value.quantity;
        })
        totalObj = {'totalQuantity': totalQuantity};
        return totalObj;
    }
	
	ms$(document).ready(function(){
		ms$("#select_shipping_method_4").attr('data-mswidget-open', '');
    
	});
      mswidget.initCartWidget({

        //получить указанный пользователем город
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
        'weight': function () { return 1*getTotalParams().totalQuantity; },

        //общая стоимость товаров в корзине
        'cost': function () { return ms_shipping_data.total_cost },

        //обработка автоматически определенного города
        'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
            ms$("form[name=MainForm] tr:contains('Доставка MultiShip') td:contains('бесплатно')").text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            mswidget.cartWidget.close();
          } else {
            ms$("form[name=MainForm] tr:contains('Доставка MultiShip') td:contains('бесплатно')").text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="select_shipping_method"]', function () {
            if (ms$(this).not('#select_shipping_method_4')) {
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
        'unSelectMsVariant': function () { ms$('#select_shipping_method_4').prop('checked', false) },

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#select_shipping_method_4').is(':checked') },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms_shipping_data.first_name },
          'recipient_last_name': function () { return ms_shipping_data.last_name },
          'recipient_phone': function () { return ms_shipping_data.phone.replace(/[^\d.]/g, ""); },
		  'recipient_comment': function () { return ms_shipping_data.address },
         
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
          ms$.each(ms_product, function(key, value){
            items.push({
            'orderitem_name': value.name,
            'orderitem_quantity': value.quantity,
            'orderitem_cost': value.itemCost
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
        'runOrderCreation': function () { select_shipping_methodClickHandler();}
      })
    })
  </script>
{/literal}
```


### Страница создания заказа
директория /site/public_html/core/tpl/user/site
файл order4_confirmation_quick.tpl.html
 и файл order4_confirmation.tpl.html

```php

{php}
if ($_GET['order_success'] && $_GET['order_success'] == 'yes'){


$order_id = $_GET['orderID'];
$order_id = json_encode($order_id);
printf("<script type='text/javascript'>var order_id = ".$order_id." </script>");


{/php}

```

```html
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=1836&sid=1178&key=c790c93789fe5dff8ccb1b86cd6ed599"></script>  
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
      //завершение загрузки корзинного виджета
      'onLoad': function () {
        //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
        //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
        mswidget.cartWidget.order.confirmOrder({'order_num': order_id })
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

```php
{php}
}
{/php}
```

**cms**: ShopCMS Для зарегистрированных пользователей

директория /site/public_html/core/tpl/user/site
файл order2_shipping.tpl.html

```php
{php}
$productsPack = array(); //общий массив товаров в корзине (кроме кол-ва)
$weight = 0; //вес
$itemCost = 0; //стоимость единицы товара
$totalCost = 0; //общая стоимость одного наименования товаров
$quantity = 0; //количество
$measures = ''; //габариты
$name = ''; //название товара
$shipping_data = array();

$cartContent = cartGetCartContent(); //содержимое корзины (кол-во и т.д.)

$ms_defined = get_defined_vars();

foreach($cartContent['cart_content'] as $cartItem){
	$itemCost = $cartItem['costUC'];
    $quantity = $cartItem['quantity'];
	$totalCost = $cartItem['costUC']*$cartItem['quantity'];
	$name = iconv('windows-1251', 'UTF-8', $cartItem['name']);
	
$productsPack[] = array('quantity' => $quantity, 'itemCost' => $itemCost, 'totalCost' => $totalCost, 'name' => $name);
}
$regUserData = array();
$user = regGetCustomerInfo2($_SESSION['log']);

$shipping_data['total_cost'] = $cartContent['total_price'];
$shipping_data['phone'] = $_SESSION['additional_field_1'];
$shipping_data['first_name'] = iconv('windows-1251', 'UTF-8', $user['first_name']);
$shipping_data['last_name'] = iconv('windows-1251', 'UTF-8', $user['last_name']);
$shipping_data['city'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_city']);
$shipping_data['address'] = iconv('windows-1251', 'UTF-8', $_SESSION['receiver_address']);

$productsPack = json_encode($productsPack);
$shipping_data = json_encode($shipping_data);


printf("<script type='text/javascript'>var ms_shipping_data = ".$shipping_data." </script>");
printf("<script type='text/javascript'>var ms_product = ".$productsPack." </script>");

{/php}
```

**Замена кнопки отправки заказа**

```html

<td class="hdbot"><a href="#" onclick="select_shipping_methodClickHandler(); return false;" style="display: none">{$smarty.const.CONTINUE_BUTTON}</a>
	<a href="#" data-mswidget-createorder>{$smarty.const.CONTINUE_BUTTON}</a>
	</td>

```