**cms**: Ucoz

### Изменения в админ. панели

в админ. панели добавлен вариант доставки MultiShip

**Главная » Интернет-магазин » Способы оплаты, доставки, валюты и курсы**

![](http://i.imgur.com/9zP9ZDe.png)

в админ панели добавлено скрытое поле для данных доставки MultiShip

**Главная » Интернет-магазин » Управление полями заказа**

![](http://i.imgur.com/cXfSPm8.png)

### Изменения в коде

В файле **Главная » Управление дизайном » Редактирование шаблонов » Страница служебных форм**

Добавлен код виджета перед закрывающим тегом body
```html
<!-- MultiShip Widget -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=1977&sid=1275&key=fef244dbdab8aa0faedcae0488c76b24"></script>
<script type="text/javascript">
 if (window.location.pathname == '/shop/checkout') {
mswidget.ready(function () {
 var HIDDEN_DESCRIPTION_ID = 'order-fld-13';
 var MS_RADIO_ID = 'del-type-12';
 var ADDRESS_ID = 'order-fld-2';
 var NAME_ID = 'order-fld-4';
 var LAST_NAME_ID = 'order-fld-3';
 var MIDDLE_NAME_ID = 'order-fld-5';
 var EMAIL_ID = 'order-fld-8';
 var PHONE_ID = 'order-fld-1';
 var COMMENT_NAME = 'order-fld-7';
 var STATION_ID = 'order-fld-11';
 var INDEX_ID = 'order-fld-10';
 var CITY_ID = 'order-fld-12';
 var ORDER_BUTTON_ID = 'order-button';
 var DELIVERY_LIST_ID = 'delivery-list';
 var MS_DESC_ID = 'ms_desc';
 mswidget.initCartWidget({
 //получить указанный пользователем город
 'getCity': function () {
 var city = ms$('#' + CITY_ID).val();
 if (city) {
 return {value: city};
 } else {
 return false;
 }
 },
 
 'setCity': function (city, region) {
 ms$('#' + CITY_ID).val(city + ', ' + region);
 },

//id элемента-контейнера
 'el': 'mswidget',

//габариты 1 единицы усредненного товара
 'length': 23,
 'width': 23,
 'height': 10,

//общее количество товаров в корзине
 'totalItemsQuantity': function () {
 var totalQty = 0;
 ms$('.order-item-cnt input').each(function () {
 totalQty += parseInt(ms$(this).val())
 });
 return totalQty;
 },

//общий вес товаров в корзине
 'weight': function () {
 return 2;
 },

//общая стоимость товаров в корзине
 'cost': function () {
 var cost = 0;
 ms$('.order-item-sum').each(function () {
 cost += parseFloat(ms$(this).text());
 });
 return cost;
 },

 'onLoad': function () {
//добавляем копию кнопки "Оформить заказ"
 var $submitButton = ms$('#' + ORDER_BUTTON_ID);
 var $newSubmitButton = $submitButton.clone();
 $newSubmitButton.attr('onclick', '').attr('data-mswidget-createorder', '');
 $submitButton.before($newSubmitButton);
 $submitButton.hide();

//при клике на вариант доставки MS открыть виджет
 ms$(document).on('click', '#' + MS_RADIO_ID, function (e) {
 mswidget.cartWidget.open();
 });

//при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
//в виджете
 ms$(document).on('click', '.' + DELIVERY_LIST_ID + ' input:radio', function () {
 if (ms$(this).not('#' + MS_RADIO_ID)) {
 mswidget.cartWidget.setDeliveryVariant(null);
 }
 });

 ms$('#' + MS_RADIO_ID).prop('checked', false);
 ms$('#' + ADDRESS_ID).val('');
 ms$('#' + MS_RADIO_ID).closest('tr').find('label[for="' + MS_RADIO_ID + '"]').append('<span id="' + MS_DESC_ID + '"></span>');
 ms$('#order-form').before('<div id="ms_errors"></div>');
 ms$('#' + HIDDEN_DESCRIPTION_ID).closest('div').hide();
     
     //обработка случая оформления заказа зарегистрированным пользователем
     var interval = setInterval(function () {
     	 var $orderNum = ms$('#cont-shop-checkout b').first();
	 if ($orderNum.length > 0) {
	     	clearInterval(interval);
	 	var orderNum = parseInt($orderNum.text());
	     	mswidget.cartWidget.order.confirmOrder({'order_num': orderNum});
	 }
     }, 500);
 },
 'onDeliveryChange': function (delivery) {
 var $descriptionBlock = ms$('#' + MS_DESC_ID);
 var $hiddenMsField = ms$('#' + HIDDEN_DESCRIPTION_ID);
 if (delivery) {
 var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
 $descriptionBlock.text(' (' + desc + ')');
 $hiddenMsField.val(desc);
 if (delivery.pickuppoint) {
 ms$('#' + ADDRESS_ID).val(desc);
 }
 var itemsCost = parseFloat(ms$('.order-total').last().text());
 var $deliveryCost = ms$('.osum.order_tax');
 var $totalCost = ms$('.osum.order_topay_curr');
 var totalCost = delivery.cost_with_rules + itemsCost;
 $deliveryCost.text(delivery.cost_with_rules + 'руб');
 $totalCost.text(totalCost + 'руб');
 mswidget.cartWidget.close();
 } else {
 $descriptionBlock.text('');
 $hiddenMsField.val('');
 }
 },
//необходимые для создания заказа поля
//возможно указывать и другие поля, см. объект Order в MultiShip SDK
 'order': {
 'recipient_first_name': function () {
 return ms$('#' + NAME_ID).val();
 },
 'recipient_last_name': function () {
 return ms$('#' + LAST_NAME_ID).val();
 },
 'recipient_middle_name': function () {
 return ms$('#' + MIDDLE_NAME_ID).val();
 },
 'recipient_phone': function () {
 return ms$('#' + PHONE_ID).val();
 },
 'recipient_comment': function () {
 return ms$('[name="' + COMMENT_NAME + '"]').val() + " | " + ms$('#' + ADDRESS_ID).val();
 },
 'recipient_email': function () {
 return ms$('#' + EMAIL_ID).val();
 },
 'deliverypoint_station': function () {
 return ms$('#' + STATION_ID).val();
 },
 'deliverypoint_index': function () {
 return ms$('#' + INDEX_ID).val();
 },
//выбранный метод оплаты
 'order_payment_method': function () {
 var CASH = 1,
 PREPAID = 3;
 var orderPaymentMethod;
 if (ms$('#pay-type-1').is(':checked')) {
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
 ms$('#order-table tr.order-item ').each(function(){
 var $tr = ms$(this);
 var item = {};
 item.orderitem_name = $tr.find('.order-item-name').text();
 item.orderitem_quantity = $tr.find('.order-item-cnt input').val();
 item.orderitem_cost = parseFloat($tr.find('.order-item-price').text());
 items.push(item);
 });
 return items;
 }
 },
 'errorsEl': 'ms_errors',
//запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
//либо если createOrderFlag вернул false
 'runOrderCreation': function () {
 shopCheckOut();
 },
//создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
 'createOrderFlag': function () {
 return ms$('#' + MS_RADIO_ID).is(':checked');
 },
//снятие выбора с варианта доставки Multiship (настроенного в CMS)
 'unSelectMsVariant': function () {
 ms$('#' + MS_RADIO_ID).prop('checked', false)
 },
//выбор варианта доставки Multiship (настроенного в CMS)
 'selectMsVariant': function () {
 ms$('#' + MS_RADIO_ID).prop('checked', true)
 },
 'autocomplete':['city'],
 'cityEl': '#' + CITY_ID,
 })
});
 }

</script>
<div id="mswidget" class="ms-widget-modal"></div>
<!-- /MultiShip Widget -->
```

В файле **/modules/cart/views/cart.view.form.php**

Добавлен код для создания заказа при оформлении

В файле **Главная » Управление дизайном » Редактирование шаблонов » Страница заказа**

```html
   <!-- MultiShip Widget -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=1977&sid=1275&key=fef244dbdab8aa0faedcae0488c76b24"></script>
<script type="text/javascript">
mswidget.ready(function () {
 mswidget.initCartWidget({
 'onLoad': function () {
 //если страница с номером только что созданного заказа, то создаем заказ в MS
 var orderNum = $('.cont-box h1').first().text().replace(/\D+/, '');
 console.log('order created: ', orderNum);
 mswidget.cartWidget.order.confirmOrder({'order_num': orderNum});
 },
 })
});
 </script>
<!-- /MultiShip Widget -->
```