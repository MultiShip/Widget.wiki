**cms**: Drupal Commerce

### Изменения в админ. панели

1. Создать через администраторскую часть способ доставки "Доставка MultiShip".

Магазин - Конфигурация - Доставка:
![](http://i.imgur.com/pKPq8Kn.png)

2.В файл /themes/текущая тема/tpl/page.tpl.php добавляем код первой части виджета:

Перед кодом виджета указываем php - условие чтобы он выводился на странице /checkout/номер_заказа

```php

<?php 

if (isset($_GET) && isset($_GET['q']) && strpos($_GET['q'],'/'))
{
$splitGet = explode('/',$_GET['q']);
// Условия для вывода первой части виджета
if (isset($splitGet[0]) && $splitGet[0] == 'checkout' && !isset($splitGet[2]))
{
?>

```

```html

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=7104&sid=5036&key=d0060439440213fe20e2492eb82c81df"></script> 
 <script type="text/javascript">

    mswidget.ready(function(){
	
	//Запись города в локальное хранилище localStorage
	ms$('#edit-customer-profile-shipping-field-shipping-city-und-0-value').change(function(){
	var city = ms$('#edit-customer-profile-shipping-field-shipping-city-und-0-value').val();
	localStorage.setItem('ms_city', JSON.stringify(city));
	
	})
	
	

	ms$('#edit-continue').css('display', 'none');
	ms$('.button-operator').before('<div><input type="button" value="Продолжить оформление заказа" data-mswidget-createorder></div>')


function getAllProducts(){

 var arrayDOM = ms$('.mini-cart-info table tr');
 var totalData = [];
 var beforeArray = [];
 var text;
 arrayDOM.each(function() {
 
    var name = ms$(this).find('td.name').text();
 var quantity = ms$(this).find('td.quantity').text().replace(/[^\d]/g, "");
 var price = ms$(this).find('td.total').text().replace(/[^\d]/g, "");
 
 beforeArray = [
 {'name': name, 'quantity': quantity, 'price': price}
 ] ;
  
 totalData.push(beforeArray);

 });

 return totalData;

}


function getTotal(){
var func = getAllProducts();
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;


ms$.each(func,function(key,value){
var objectsAll = value;
ms$.each(objectsAll,function(ind,val){
totalQuantity += parseInt(val.quantity);
totalPrice += parseFloat(val.price)*parseInt(val.quantity);
});

});

totalObject = {'quantity':totalQuantity, 'price':totalPrice}

return totalObject;

}


function getWeight(){



}


 
      mswidget.initCartWidget({
    	
        //автодополнение
        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

          //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return true},
		'validateDelivery' : false,

		'totalItemsQuantity': function () { return getTotal().quantity },
		'weight': function () { return 5; },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс         
          'recipient_last_name': function () { 
		  //Вся обработка селекторов для определенного элемента, пишется в блоке-функции этого элемента
		  var surname = ms$('#edit-customer-profile-shipping-field-shipping-fio-und-0-value').val().split(" ");
		  var splittedSurname = surname[0];
		  return splittedSurname
		  
		  },
          'recipient_phone': function () { return ms$('#edit-customer-profile-shipping-field-shipping-phone-und-0-value').val(); },
          'deliverypoint_street': function () { return ms$('#edit-customer-profile-shipping-field-shipping-street-und-0-value').val(); },
          'deliverypoint_house': function () { return ms$('#edit-customer-profile-shipping-field-shipping-house-und-0-value').val(); },
          'deliverypoint_index': function () { return ms$('#edit-customer-profile-shipping-field-shipping-zip-und-0-value').val(); },

        
        
	

          //товарные позиции в заказе (возможные )
          //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
           'order_items': function item() {
            var items = [];
		var func = getAllProducts();
		
		ms$.each(func,function(key,value){
		var objectsAll = value;
		ms$.each(objectsAll,function(ind,val){

            items.push({
              'orderitem_name': val.name,
              'orderitem_quantity': val.quantity,
              'orderitem_cost': val.price
            });
           });

	});
		
            return items;
          }
		
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('#commerce-checkout-form-checkout').submit() }
      })
    })
  </script>

```

```php

<?php
}

```

3.В файл /themes/текущая тема/tpl/page.tpl.php добавляем код второй части виджета:

Перед кодом виджета указываем php - условие чтобы он выводился на странице /checkout/номер_заказа/shipping

```php

{php}

if (isset($splitGet[0]) && $splitGet[0] == 'checkout' && isset($splitGet[2]) && $splitGet[2] == 'shipping')
{
print_r($_SESSION);
?>
```
```html

<div id="mswidget" class="ms-widget-modal"></div>



<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=7104&sid=5036&key=d0060439440213fe20e2492eb82c81df"></script> 
 <script type="text/javascript">

    mswidget.ready(function(){

	ms$("label[for='edit-commerce-shipping-shipping-service-ms-delivery']").text('Доставка MultiShip (работает в тестовом режиме)');

	ms$('#edit-commerce-shipping-shipping-service').after('<div id="delivery_description" style="color: red;"></div>');

	ms$('#edit-continue').css('display', 'none');
	ms$('.button-operator').before('<div><input type="button" value="Продолжить оформление" data-mswidget-createorder></div>')

function getAllProducts(){

 var arrayDOM = ms$('.mini-cart-info table tr');
 var totalData = [];
 var beforeArray = [];
 var text;
 arrayDOM.each(function() {
 
    var name = ms$(this).find('td.name').text();
 var quantity = ms$(this).find('td.quantity').text().replace(/[^\d]/g, "");
 var price = ms$(this).find('td.total').text().replace(/[^\d]/g, "");
 
 beforeArray = [
 {'name': name, 'quantity': quantity, 'price': price}
 ] ;
  
 totalData.push(beforeArray);

 });

 return totalData;

}


function getTotal(){
var func = getAllProducts();
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;


ms$.each(func,function(key,value){
var objectsAll = value;
ms$.each(objectsAll,function(ind,val){
totalQuantity += parseInt(val.quantity);
totalPrice += parseFloat(val.price)*parseInt(val.quantity);
});

});

totalObject = {'quantity':totalQuantity, 'price':totalPrice}

return totalObject;

}






 ms$(".form-type-radio:contains('Доставка MultiShip')").attr('data-mswidget-open', '');


 
 
      mswidget.initCartWidget({

        //получить указанный пользователем город
        'getCity': function () {
	 
          var city = JSON.parse(localStorage.ms_city);
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

         //общее количество товаров в корзине
        'totalItemsQuantity': function () { return getTotal().quantity },

        //общий вес товаров в корзине
        'weight': function () { return 1 },
		
		//Виджет требует параметр ORDER, но так как ордер уже заполнел в куки - передаем пустой массив
		'order' : {},

        //общая стоимость товаров в корзине
        'cost': function () { return getTotal().price },

        //габариты и количество по каждому товару в корзине
        'itemsDimensions': function () {return [
          [10,15,10,2],
          [20,15,5,1]
        ]},

       
        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            mswidget.cartWidget.close();
	localStorage.setItem('ms_delivery', JSON.stringify(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery))); 

	ms$("label[for='edit-commerce-shipping-shipping-service-ms-delivery']").text('Доставка MultiShip: '+ 
	delivery.cost_with_rules + ' руб.');

          } else {
            ms$('#delivery_description').text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('#edit-commerce-shipping-shipping-service-ms-delivery')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });

       
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#edit-commerce-shipping-shipping-service-ms-delivery').prop('checked', false) },


        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#edit-commerce-shipping-shipping-service-ms-delivery').is(':checked') },

       
       

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('#commerce-checkout-form-shipping').submit() }
      })
    })
  </script>

```
```php

<?php
}

```

4.В файл /themes/текущая тема/tpl/page.tpl.php добавляем код виджета, для страницы успешного создания заказа:

Перед кодом виджета указываем php - условие чтобы он выводился на странице /checkout/номер_заказа/complete

```php

if (isset($splitGet[0]) && $splitGet[0] == 'checkout' && isset($splitGet[2]) && $splitGet[2] == 'complete')
// 3 часть виджета(успешное создание)
{
?>
```
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=7104&sid=5036&key=d0060439440213fe20e2492eb82c81df"></script> 

<script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num':ms$('.checkout-completion-message').text().replace(/[^\d]/g, "")})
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
```php

<?php
}

```

5.В файл /themes/текущая тема/tpl/page.tpl.php добавляем следующий код, чтобы вывести информацию о доставке на странице /checkout/номер_заказа/review:

```php

if (isset($splitGet[0]) && $splitGet[0] == 'checkout' && isset($splitGet[2]) && $splitGet[2] == 'review')
// страница rewiew
{
?>
```
```html

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=7104&sid=5036&key=d0060439440213fe20e2492eb82c81df"></script> 
<script type="text/javascript">
mswidget.ready(function(){
var delivery = JSON.parse(localStorage.ms_delivery);

ms$("tr:contains('доставке')").after(delivery);
});
</script>
```
```php
<?php
}

```
