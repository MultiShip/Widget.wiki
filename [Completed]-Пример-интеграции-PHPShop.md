**cms**: PHPShop Enterprise 366001

### Изменения в админ. панели
Добавляем способы доставки:
![](http://i.imgur.com/mg8HPft.jpg)
![](http://i.imgur.com/KP2KJjn.jpg)

### Добавленный код
В файле /phpshop/templates/<тема сайта>/order/main_order_forma.tpl размещаем контейнеры, скрытые поля, основной код виджета, а так же подменяем кнопку отправки:
```html
<div id="ms_errors"></div>
<input type="hidden" name="msdelivery_cost" id="msdelivery_cost">
<div id="mswidget" class="ms-widget-modal"></div>
```
```html
<!--оригинал-->
<td style="display:none;"><img src="images/shop/brick_go.gif"  border="0" align="absmiddle">
<a href="javascript:OrderChek();" class=link>Оформить заявку</a></td>
<!--наша-->
<td><img src="images/shop/brick_go.gif"  border="0" align="absmiddle">
<a href="" onclick="return false;" class=link data-mswidget-createorder >Оформить заявку</a></td>
```
```html
<script type="text/javascript">var ms_cart = @cart_content@;</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
<script type="text/javascript">
	function resetMsDelivery(){
		if (ms$('#dostavka_metod').val() != 16 || ms$('#dostavka_metod').val() != 17) {
			mswidget.cartWidget.setDeliveryVariant(null);
			ms$('#msdelivery_cost').val('');
		}
	}
    mswidget.ready(function(){
		mswidget.initCartWidget({
			'getCity': function () {
				var city = ms$('#ms_city').val();
				if (city) {
					return {value: city};
				} else {
					return false;
				}
			},
			'setCity': function (city, region) { ms$('#ms_city').val(city + ', ' + region) },
			'el': 'mswidget',
			'totalItemsQuantity': function () { return @cart_num@ },
			'weight': function () { return (@cart_weight@/1000) },
			'cost': function () { return @cart_sum@ },
			'onDeliveryChange': function (delivery) {
				if (delivery) {
					UpdateDelivery(ms$('#dostavka_metod').val(), delivery.cost_with_rules);
					setTimeout(function() { ms$('#dostavka_metod').after('<div id="ms_descr">' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery) + '</div>') }, 300);
					ms$('#msdelivery_cost').val(delivery.cost_with_rules);
					mswidget.cartWidget.close();
				}
			},
			'onLoad': function () {		
				var $cityField = ms$('<tr><td align="right" >Город:</td><td>' +
					'<input type="text" id="ms_city" style="width:300px; height:18px; font-family:tahoma; font-size:11px; color:#4F4F4F" @formaLock@>'
					+ '</td></tr>');
				ms$('b:contains("Заказ")').closest('tr').after($cityField);
			},
			'order': {
				'recipient_first_name': function () { return ms$('input[name="name_person"]').val().split(' ')[1] || ms$('input[name="name_person"]').val().split(' ')[0] },
				'recipient_last_name': function () { return ms$('input[name="name_person"]').val().split(' ')[0] },
				'recipient_phone': function () { return ms$('input[name="tel_code"]').val() + ms$('input[name="tel_name"]').val() },
				'recipient_email': function () { return ms$('input[name="mail"]').val() },
				'recipient_comment': function () { return ms$('textarea[name="adr_name"]').val() },
				'order_payment_method': function () {
					var CASH = 1,
						PREPAID = 3;
					var orderPaymentMethod;
					if (ms$('#order_metod').val() == 3) {
						orderPaymentMethod = CASH;
					} else {
						orderPaymentMethod = PREPAID;
					}
					return orderPaymentMethod
				},
				'order_items': function () {
					var items = [];
					ms$.each(ms_cart, function (index, item) {
						items.push({
							'orderitem_name': item.name,
							'orderitem_quantity': item.num,
							'orderitem_cost': parseFloat(item.price)
						});
					})
					return items;
				}
			},
			'createOrderFlag': function () { return (ms$('#dostavka_metod').val() == 16 || ms$('#dostavka_metod').val() == 17) ? true : false },
			'errorsEl': 'ms_errors',
			'runOrderCreation': function () { OrderChek() }
		})
    })
</script>
```

В файле /phpshop/core/order.core/delivery.php редактируем отображение вариантов доставки, чтобы наши варианты открывали виджет:
```html
<SELECT onchange="((this.value == 16 || this.value == 17) ? mswidget.cartWidget.open() : UpdateDelivery(this.value));resetMsDelivery();" name="dostavka_metod" id="dostavka_metod">
```

В файле /phpshop/core/order.core.php записываем содержимое корзины в переменную для передачи в скрипт:
```php
$cartContent = $this->PHPShopCart->getArray();
foreach($cartContent as &$item){
	$item['name'] = iconv('cp1251', 'utf-8', $item['name']);
}
$this->set('cart_content', json_encode($cartContent));
```

В файле /phpshop/core/done.core.php записываем номер заказа в переменную для передачи в скрипт:
```php
$this->set('order_id', (int)$_POST['ouid']);
```
Там же принимаем стоимость доставки из скрытого поля для записи в письмо, отправляемое заказчику:
```php
if(isset($_POST['msdelivery_cost']) && !empty($_POST['msdelivery_cost'])) $this->delivery = $_POST['msdelivery_cost'];
```

В файле /java/phpshop.js редактируем функцию UpdateDelivery(xid), чтобы она принимала нашу стоимость доставки для отображения на странице заказа:
```javascript
function UpdateDelivery(xid, ms_cost) {
	ms_cost = ms_cost || null;
    var req = new Subsys_JsHttpRequest_Js();
    var sum = document.getElementById('OrderSumma').value;
    var wsum = document.getElementById('WeightSumma').innerHTML;
    req.onreadystatechange = function() {
        if (req.readyState == 4) {
            if (req.responseJS) {
                document.getElementById('DosSumma').innerHTML = (req.responseJS.delivery||'');
                document.getElementById('d').value = xid;
                document.getElementById('TotalSumma').innerHTML = (req.responseJS.total||'');
                document.getElementById('seldelivery').innerHTML = (req.responseJS.dellist||'');
            }
        }
    }
    req.caching = false;
    // Подготваливаем объект.
    // Реальное размещение
    var dir=dirPath();
		
    req.open('POST', dir+'/phpshop/ajax/delivery.php', true);
    req.send({
        xid: xid,
        sum: sum,
        wsum: wsum,
	    ms_cost: ms_cost
    });
}
```

В файле phpshop/ajax/delivery.php принимаем стоимость доставки, отправленную js-функцией, указанной выше:
```php
if($_REQUEST['ms_cost'] != null) $GetDeliveryPrice = $_REQUEST['ms_cost'];
```

В файле /phpshop/templates/<тема сайта>/order/order_forma_message.tpl вставляем код виджета для отправки заказа в MultiShip:
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
<script type="text/javascript">
    mswidget.ready(function(){
		mswidget.initCartWidget({
			'onLoad': function () {
				mswidget.cartWidget.order.confirmOrder({'order_num': @order_id@})
					.done(function (data) {
						if (data.status == 'ok') {
							console.log('Заказ создан успешно. ', data)
						} else {
							console.log('При создании заказа были ошибки.', data)
						}
					});
			}
		})
    })
</script>
```