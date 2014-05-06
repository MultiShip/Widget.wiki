**cms**: CMS OpenCart

Свой способ доставки в OpenCart из админки создать невозможно, поэтому создаем с помощью добавления новых файлов. Создаем свой способ доставки MultiShip на основании существующего способа Flat (некоторые моменты создания способа были взяты здесь - http://www.cleverscript.ru/cms/opencart/79-opencart-shipment-method.html#.U1e6q58Qsik)

1. admin/language/russian/shipping/
копируем файл flat.php и переименовываем его в multiship.php заменяем в нем все нужные значения
2. admin/controller/shipping/
копируем файл flat.php и переименовываем его в multiship.php Это контроллер модуля! В нем заменяем все flat на multiship, а также переименовываем имя класса контроллера с class ControllerShippingFlat на ControllerShippingMultiship
3. admin/view/template/shipping/
копируем файл flat.tpl и переименовываем его в multiship.tpl и заменяем в нем все упоминания flat на multiship (или свое).
4. catalog/model/shipping/
копируем файл flat.php и переименовываем его в multiship.php Это модель модуля! В ней заменяем все flat на multiship, а также переименовываем имя класса модели с class ModelShippingFlat на ModelShippingMultiship
5. catalog/language/russian/shipping/
копируем файл flat.php и переименовываем его в multiship.php заменяем в нем все нужные значения.

После создания нового способа, он становится доступным в админке

![](http://i.imgur.com/lRk1L6p.png)

Далее редактируем шаблон оформления заказа, в данном случае переделанный под названием uniform, который находится в /catalog/view/theme/YOUR_THEME/template/checkout

### 1. Подмена кнопки "Оформить заказ":

Было:

```html
 <button style="display: none" onclick="document.getElementById('guest').submit();" class="button" type="button"><span><span><span><?php echo $button_continue; ?></span>
</span>
</span>
</button>
```

Стало:

```html
<div style="float: right;" ><input class="button" type="button" value="<?php echo $button_continue; ?>" data-mswidget-createorder></div>
```

### 2. Добавить на страницу скрытое поле для того, чтобы пушить туда стоимость доставки для дальнейшего учета этой стоимости:

```html
<input id="ms_delivery_cost" type="hidden" name="ms_delivery_cost" /> 
```

### 3. На странице необходимо найти блок с кодом, в котором доступна переменная $products и после проверки на доступность вставить код:

```php
<?php 
$productsPack = json_encode($products);
printf("<script type='text/javascript'>var ms_products = ".$productsPack." </script>"); 
?>
```

далее js код (уже внизу страницы)

```html
<div id="mswidget" class="ms-widget-modal"></div>

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=XXXX&sid=XXXX&key=XXXXXXXXXXXXXXXXXXXXXXX"></script>  
<script type="text/javascript">
    mswidget.ready(function(){
	ms$('input[value="multiship.multiship"]').attr('data-mswidget-open', '');
	ms$(".sp-methods:contains('MultiShip')").append("<div style='font-weight: bold; color: darkred' id='delivery_description'></div>");
	ms$("label[for='multiship.multiship']:contains('0')").hide();
	function getTotalParams(){
        var totalQuantity = 0;
        var cost = weight = 0;
        var totalObj = {};
        ms$.each(ms_products, function(key, value){
			value.total = value.total.replace(/[^\d.]/g, "");
            totalQuantity += value.quantity;
            cost += parseFloat(value.total);
        })
        totalObj = {'cost':cost, 'totalQuantity': totalQuantity};
        return totalObj;
    }
	
      mswidget.initCartWidget({

        //получить указанный пользователем город
        'getCity': function () {
          var city = ms$('#city').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return getTotalParams().totalQuantity; },

        //общий вес товаров в корзине
        'weight': function () { return 0; },

        //общая стоимость товаров в корзине
        'cost': function () { return getTotalParams().cost; },

        //обработка автоматически определенного города
        'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
		  ms$('input[value="multiship.multiship"]').prop('checked', true);
            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			ms$('#ms_delivery_cost').val(delivery.cost_with_rules);
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="shipping_method"]', function () {

            if (ms$(this).not('input[value="multiship.multiship"]')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('input[value="multiship.multiship"]').prop('checked', false) },


        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('input[value="multiship.multiship"]').is(':checked') },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms$('input[name=firstname]').val(); },
          'recipient_last_name': function () { return ms$('input[name=lastname]').val(); },
          'recipient_phone': function () { return ms$('input[name=telephone]').val(); },
          'recipient_comment' : function () { return ms$('input[name=address_1]').val() },
		  'recipient_email' : function () { return ms$('.form_section input[name=email]').val() },

          //выбранный метод оплаты
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('#cod').is(':checked')) {
              orderPaymentMethod = CASH;
            } else {
              orderPaymentMethod = PREPAID;
            }
            return orderPaymentMethod
          },

          //товарные позиции в заказе (возможные )
          //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
          'order_items': function () {

          var items = [];
          ms$.each(ms_products, function(key, value){
            items.push({
            'orderitem_name': value.name.replace(/[,]/g, "-"),
            'orderitem_quantity': value.quantity,
            'orderitem_cost': value.price.replace(/[^\d.]/g, "")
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
        'runOrderCreation': function () { document.getElementById('guest').submit(); }
      })
    })
  </script>
```


### 4. Перед формой заказа вставить код с ошибками

```html
<div id="ms_errors"></div>
```

### 5. Учет стоимости доставки в самой CMS (может отличаться)
файл /www/catalog/controller/checkout/uniform.php

находим участок кода 

```php
if (($this->request->server['REQUEST_METHOD'] == 'POST') && $this->validate()) {
    if (isset($this->request->post['shipping_method'])) {
```

и вставляем код 

```php
if ($shipping[0] == 'multiship' && !empty($_POST['ms_delivery_cost'])){
				$this->session->data['shipping_methods'][$shipping[0]]['quote'][$shipping[1]]['cost'] = $_POST['ms_delivery_cost'];
				}
```

теперь и по почте и в самой ЦМС стоимость доставки будет везде указана.



### 5. Завершающий этап - страница успешного оформления заказа
директория: /www/catalog/view/theme/site_template/template/common
файл: success.tpl

```html

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=5118&sid=3462&key=95a26d45848a679b51737a1cae78363e"></script> 
                 <script type="text/javascript">
    mswidget.ready(function(){
	var order_num = ms$(".col-main p:contains('Номер')").text().replace(/[^\d.]/g, "");
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num': order_num})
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