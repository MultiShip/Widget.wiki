**cms**: Joomla, компонент VirtueMart.

### Изменения в админ. панели
Добавляем способ и соответствующий ему тариф доставки.
![](http://i.imgur.com/j1GwStp.jpg)
![](http://i.imgur.com/UkLYG8U.jpg)

### Добавленный код
В файле /httpdocs/administrator/components/com_virtuemart/html/checkout.without_register_form.php
добавляем контейнеры:
```html
<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal"></div>
```

Редактируем вывод способов доставки, добавляя в способ Multiship атрибут data-mswidget-open и контейнер для описания доставки:
```php
<input name="checkout[shipping]" value="<?=$cost?>" class="radio" type="radio" <?php if(!isset($checkout['shipping']) && $cost===0 || isset($checkout['shipping']) && $cost==$checkout['shipping']) echo $checked; ?> <?if($name == 'Доставка MultiShip:') echo 'data-mswidget-open';?>/> <?=$name?> <?if($name == 'Доставка MultiShip:') echo '<div id="ms_descr">Выберите вариант доставки</div>';?>
```

Для передачи стоимости и описания доставки на бэкэнд введем скрытые поля:
```html
<input id="delivery_cost" name="delivery_cost" style="display:none;" type="text"/>
<input id="delivery_desc" name="delivery_desc" style="display:none;" type="text"/>
```

Принимаем данные из скрытого поля:
```php
if(isset($_POST['delivery_cost']) && $_POST['delivery_cost'] != '') 
	{
		$checkout['shipping'] = $_POST['delivery_cost'];
	}
if(isset($_POST['delivery_desc']) && $_POST['delivery_desc'] != '') 
	{
		$msDelivery = $_POST['delivery_desc'];
	}
```

Для отправки описания доставки в письме для юзера к коду
```php
if($shipping[$checkout['shipping']]) 
{
	   $message .= "Доставка: ".$shipping[$checkout['shipping']]."\n";
	   $message .= "--------------------------------------------------\n";
}
```
добавим:
```php
if(isset($msDelivery) && $msDelivery != '') // from MultiShip: описание доставки
{
	$message .= "Доставка: ".$msDelivery."\n";
	$message .= "--------------------------------------------------\n";
}
```

Для создания заказа подменим submit-кнопку своей с атрибутом data-mswidget-createorder, а исходную скроем:
```html
<input type="submit"  value="Отправить" class="button" style="width:auto;text-align:center;display:none;" />
<input type="button" value="Отправить" class="button" style="width:auto;text-align:center" data-mswidget-createorder />
```

Полный скрипт виджета (используются вручную введенные габариты заказа; поле "Город" отсутствует, поэтому getCity: return false):
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
<script type="text/javascript">
    mswidget.ready(function(){
	  $.noConflict(true);
	  var q = 0;
      mswidget.initCartWidget({
		'getCity': function () { return false },
        'el': 'mswidget',
        'length': 30,
        'width': 30,
        'height': 10,
        'totalItemsQuantity': function () { 
			<? foreach ($_SESSION['cart'] as $item):?>
			q += <?=is_array($item) ? $item['quantity'] : 0;?>;
			<? endforeach;?>
			return q;
		},
        'weight': function () { return (q * 1.2).toFixed(1) },
        'cost': function () { return <?=$ps_checkout->_subtotal;?> },
		'onDeliveryChange': function (delivery) {
          if (delivery) {
            ms$('#ms_descr').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			ms$('#delivery_cost').val(delivery.cost_with_rules);
			ms$('#delivery_desc').val('Доставка MultiShip: ' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			if (delivery.pickuppoint_id) {
				ms$('#address').val(delivery.address);
			}
            mswidget.cartWidget.close();
          } else {
            ms$('#ms_descr').text('Выберите вариант доставки')
			ms$('#delivery_cost').val('');
			ms$('#delivery_desc').val('');
			ms$('#address').val('');
          }
        },
		'onLoad': function () {
		  ms$('[data-mswidget-open]').prop('checked', false);
          ms$(document).on('click', 'input:radio[name="checkout[shipping]"]', function () {
            if (ms$(this).not('[data-mswidget-open]')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });
		  if(<?=$order_id ? $order_id : '""'?>) {
			mswidget.cartWidget.order.confirmOrder({'order_num': "<?=$order_id?>"})
			  .done(function (data) {
				if (data.status == 'ok') {
				  console.log('Заказ создан успешно. ', data)
				} else {
				  console.log('При создании заказа были ошибки.', data)
				}
			  });
		  }
        },
		'selectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', true) },
		'unSelectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', false) },
		'createOrderFlag': function () { return ms$('[data-mswidget-open]').is(':checked') },
		'errorsEl': 'ms_errors',
		'order':{
		  'recipient_first_name': function () { return (ms$('input[name="checkout[name]"]').val() || 'anonimous') },
		  'recipient_phone': function () { return ms$('input[name="checkout[phone]"]').val() },
		  'recipient_email': function () { return ms$('input[name="checkout[email]"]').val() },
		  'recipient_comment': function () { return (ms$('#comment').val() + ' _Адрес: ' + (ms$('input[name="checkout[address]"]').val() || 'нет адреса') + '_') },
		  'order_items': function () {
            var items = [];
			<?for($i=0;$i<count($product_rows);$i++):?>
            items.push({
              'orderitem_name': "<?echo strip_tags($product_rows[$i]['product_name'])?>",
              'orderitem_quantity': <?=$cart[$i]['quantity']?>,
              'orderitem_cost': <?=(int)preg_replace("/[^0-9]/", '', $product_rows[$i]['product_price'])?>
            });
			<?endfor;?>
            return items;
          },
		  'order_payment_method': function () {
			var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('input[name="checkout[payment_method_id]"]').is(':checked') && ms$('input[name="checkout[payment_method_id]"]').val() == 2) {
              orderPaymentMethod = CASH;
            } else {
              orderPaymentMethod = PREPAID;
            }
            return orderPaymentMethod;
		  }
		},
		'runOrderCreation': function () { ms$('#submit_wrap input[type="submit"]').trigger('click') }
	  })
    })
  </script>
```