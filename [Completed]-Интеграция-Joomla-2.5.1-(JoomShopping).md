**cms**: Joomla 2.5.1 (компонент JoomShopping)

### Изменения в админ. панели
Добавляем способ доставки и привязываем его к необходимым способам оплаты.
![](http://i.imgur.com/L2B3pSm.jpg)

### Добавленный код
В файле /public_html/components/com_jshopping/templates/default/checkout/shipping.php
добавляем контейнеры:
```html
<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal"></div>
```

Редактируем вывод способов доставки, добавляя в способ Multiship атрибут data-mswidget-open (id способа Multiship = 3):
```html
<input type = "radio" name = "sh_pr_method_id" id = "shipping_method_<?php print $shipping->sh_pr_method_id?>" value="<?php print $shipping->sh_pr_method_id ?>" <?php if ($shipping->sh_pr_method_id==$this->active_shipping){ ?>checked = "checked"<?php } ?> <?php if ($shipping->sh_pr_method_id==3){ ?> data-mswidget-open <?php } ?>/>
```

Для передачи стоимости доставки на бэкэнд введем скрытое поле:
```html
<input style="display:none;" type="text" name="ms_delivery" id="ms_delivery" />
```

Для создания заказа подменим submit-кнопку своей с атрибутом data-mswidget-createorder, а исходную скроем:
```html
<input style="display:none;" type = "submit" class = "button" value = "<?php print _JSHOP_NEXT ?>" />
<input type = "button" class = "button" value = "<?php print _JSHOP_NEXT ?>" data-mswidget-createorder />
```

Полный скрипт виджета (используются вручную введенные габариты заказа, т.к. они не указаны в cms, и метод оплаты, т.к. он один):
```html
<?php $msCart = json_encode(unserialize($_SESSION['__default']['cart']));  //данные о заказе из сессии
printf("<script type='text/javascript'>var msCart = ".$msCart." </script>");
$msRecipient = json_encode($this->user);  //данные о покупателе
printf("<script type='text/javascript'>var msRecipient = ".$msRecipient." </script>");?>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script></script>
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
		'getCity': function () {
		  var d_city = msRecipient.d_state ? msRecipient.d_city + ', ' + msRecipient.d_state : msRecipient.d_city;
          var city = msRecipient.state ? msRecipient.city + ', ' + msRecipient.state : msRecipient.city;
          if (d_city) {
            return {value: d_city};
		  } else if (city) {
		    return {value: city};
          } else {
            return false;
          }
        },
		'el': 'mswidget',
		'length': 30,
        'width': 30,
        'height': 5,
		'totalItemsQuantity': function () { return msCart.count_product },
		'weight': function () { return msCart.count_product * 0.7 },
		'cost': function () { return msCart.price_product },
		'unSelectMsVariant': function () { ms$('#shipping_method_3').prop('checked', false) },
		'selectMsVariant': function () { ms$('#shipping_method_3').prop('checked', true) },
		'onLoad': function () {
		  ms$('#shipping_method_3').prop('checked', false)
		  ms$('#shipping_method_3').siblings('label').text('Доставка MultiShip ( -- руб.)');
          ms$(document).on('click', 'input:radio[name="sh_pr_method_id"]', function () {
            if (ms$(this).not('#shipping_method_3')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          })
        },
		'onDeliveryChange': function (delivery) {
          if (delivery) {
            ms$('#shipping_method_3').siblings('div').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            ms$('#shipping_method_3').siblings('label').text('Доставка MultiShip (' + delivery.cost_with_rules + ' руб.)');
			ms$('#ms_delivery').val(delivery.cost_with_rules);
            mswidget.cartWidget.close();
          } else {
            ms$('#shipping_method_3').siblings('div').text('');
			ms$('#shipping_method_3').siblings('label').text('Доставка MultiShip ( -- руб.)');
          }
        },
		'errorsEl': 'ms_errors',
		'createOrderFlag': function () { return ms$('#shipping_method_3').is(':checked') },
		'runOrderCreation': function () { ms$('input[type="submit"]').trigger('click') },
		'order': {
			'recipient_first_name': function () { return msRecipient.d_f_name || msRecipient.f_name },
			'recipient_last_name': function () { return msRecipient.d_l_name || msRecipient.l_name },
			'recipient_phone': function () { return msRecipient.d_phone || msRecipient.phone },
			'recipient_email': function () { return msRecipient.d_email || msRecipient.email },
            'deliverypoint_street': function () { return msRecipient.d_street || msRecipient.street },
			'deliverypoint_house': function () { return msRecipient.d_home || msRecipient.home },
			'deliverypoint_index': function () { return msRecipient.d_zip || msRecipient.zip },
			'order_items': function () {
				var items = [];
				msCart.products.each( function (item) {
					items.push({
					  'orderitem_name': item.product_name,
					  'orderitem_quantity': item.quantity,
					  'orderitem_cost': item.price
					});
				})
				return items;
			},
			'order_payment_method': function () { return 1 }
		}
	})
  })
</script>
```

Теперь необходимо отредактировать файл /public_html/components/com_jshopping/controllers/checkout.php

В функции function step4() в блок
```php
$view_name = "checkout";
$view_config = array("template_path"=>JPATH_COMPONENT."/templates/".$jshopConfig->template."/".$view_name);
$view = $this->getView($view_name, getDocumentType(), '', $view_config);
$view->setLayout("shippings");
$view->assign('shipping_methods', $shippings);
$view->assign('active_shipping', $active_shipping);
$view->assign('config', $jshopConfig);
$view->assign('checkout_navigator', $checkout_navigator);
$view->assign('small_cart', $small_cart);
$view->assign('action', SEFLink('index.php?option=com_jshopping&controller=checkout&task=step4save',0,0,$jshopConfig->use_ssl));
$dispatcher->trigger('onBeforeDisplayCheckoutStep4View', array(&$view));
$view->display();
``` 

добавим:
```php
$view->assign('user', $adv_user);
```

В функцию function step4save() после блока 
```php
$sh_pr_method_id = JRequest::getInt('sh_pr_method_id');

$shipping_method_price = JTable::getInstance('shippingMethodPrice', 'jshop');
$shipping_method_price->load($sh_pr_method_id);

$sh_method = JTable::getInstance('shippingMethod', 'jshop');
$sh_method->load($shipping_method_price->shipping_method_id);
```

добавим строку для принятия данных из скрытого поля ms_delivery:
```php
if($shipping_method_price->shipping_method_id == 3)$shipping_method_price->shipping_stand_price=$_POST['ms_delivery'];
```

Наконец, в функцию function finish() в блоке
```php
$view_name = "checkout";
$view_config = array("template_path"=>JPATH_COMPONENT."/templates/".$jshopConfig->template."/".$view_name);
$view = $this->getView($view_name, getDocumentType(), '', $view_config);
$view->setLayout("finish");
$view->assign('text', $text);
$view->display();
```

добавим:
```php
$view->assign('order_id', $order_id);
```

И последнее - в файле /public_html/components/com_jshopping/templates/default/checkout/finish.php
добавляем скрипт на отправку заказа в Multiship:
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script></script>
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
		'onLoad': function () {
			mswidget.cartWidget.order.confirmOrder({'order_num': <?php echo $this->order_id ?>}).done(function (data) {
				if (data.status == 'ok') {
					console.log('Заказ успешно создан в MultiShip', data)
				} else {
					console.log('Заказ не создан', data)
				}
			})
		}
	})
  })
</script>
```