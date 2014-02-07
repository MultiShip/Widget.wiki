**cms**: OpenCart 1.5.4.1 + модуль Simple

### Изменения в админ. панели
В "Модули доставки"->"Расширенный самовывоз" добавляем способ доставки MultiShip:
![](http://i.imgur.com/1TGkScr.jpg)

### Добавленный код
В файле /catalog/view/theme/<тема сайта>/template/checkout/simplecheckout_shipping.tpl
редактируем отображение доставки:
```html
<input type="radio" name="shipping_method" value="<?php echo $quote['code']; ?>" id="<?php echo $quote['code']; ?>" <?php if ($quote['code'] == $code) { ?>checked="checked"<?php } ?> <?php if ($quote['code'] != 'pickup_advanced.point_11') echo 'onchange="simplecheckout_reload(\'shipping_changed\');"' ?> <?php if ($quote['code']=='pickup_advanced.point_11') echo 'data-mswidget-open'; ?> />
```

В файле /catalog/view/theme/<тема сайта>/template/checkout/simplecheckout.tpl
добавляем контейнеры и скрытые поля:
```html
<div id="mswidget" class="ms-widget-modal"></div>
<div id="ms_errors"></div>
<input type="hidden" name="ms_delivery_cost" />
```
Подменяем кнопку:
```html
<a style="display:none;" class="button btn" onclick="simplecheckout_submit();" id="simplecheckout_button_confirm"><span><?php echo $button_order; ?></span></a> //оригинальная
<a class="button btn" data-mswidget-createorder ><span><?php echo $button_order; ?></span></a> //мультишиповская
```

В файл /catalog/view/theme/<тема сайта>/template/common/footer.tpl
уходит основной скрипт (перед тегом /body):
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script> 
<script type="text/javascript">
	mswidget.ready(function(){
		$(document).ajaxSuccess(function(){
			if($('input[value="pickup_advanced.point_11"]').is(':checked')){
				var cost = getCookie('ms_cost');
				$('[name="ms_delivery_cost"]').val(cost);
			}
		});
		
		function setCookie (name, value) {
			var expires;
			var date = new Date();
			date.setTime(date.getTime() + (24 * 60 * 60 * 1000));
			expires = "; expires=" + date.toGMTString();
			document.cookie = name + "=" + value + expires + "; path=/";
		};

		function getCookie(c_name) {
			if (document.cookie.length > 0) {
				c_start = document.cookie.indexOf(c_name + "=");
				if (c_start != -1) {
					c_start = c_start + c_name.length + 1;
					c_end = document.cookie.indexOf(";", c_start);
					if (c_end == -1) {
						c_end = document.cookie.length;
					}
					return unescape(document.cookie.substring(c_start, c_end));
				}
			}
			return "";
		};
		
		mswidget.initCartWidget({
			'getCity': function () {
			  var city = ms$('#checkout_customer_main_city').val();
			  if (city) {
				return {value: city};
			  } else {
				return false;
			  }
			},
			'el': 'mswidget',
			'errorsEl': 'ms_errors',
			'length': 15,
			'width': 15,
			'height': 15,
			'totalItemsQuantity': function () { return <?php echo $this->cart->countProducts(); ?> },
			'weight': function () { return <?php echo $this->cart->getWeight(); ?> },
			'cost': function () { return <?php echo $this->cart->getSubTotal(); ?> },
			'onDeliveryChange': function (delivery) {
			  if (delivery) {
				ms$('.title [for="pickup_advanced.point_11"]').append('<div>' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery) + '</div>');
				ms$('[name="ms_delivery_cost"]').val(delivery.cost_with_rules);
				setCookie('ms_cost', delivery.cost_with_rules);
				mswidget.cartWidget.close();
				simplecheckout_reload('shipping_changed');
			  } else {
				ms$('.title [for="pickup_advanced.point_11"]').text('Доставка MultiShip')
			  }
			},
			'onLoad': function () {
			  ms$('input[value="pickup_advanced.point_11"]').prop('checked', false);
			  ms$(document).on('click', 'input:radio[name="shipping_method"]', function () {
				if (ms$(this).not('input[value="pickup_advanced.point_11"]')) {
				  mswidget.cartWidget.setDeliveryVariant(null);
				}
			  });
			  if(document.documentURI.indexOf('checkout-success') != -1){
				mswidget.cartWidget.order.confirmOrder({'order_num': <?php echo $this->session->data['last_order_id']?>})
				.done(function (data) {
				  if (data.status == 'ok') {
					console.log('Заказ создан успешно. ', data)
                  } else {
					console.log('При создании заказа были ошибки.', data)
                  }
				});
			  }
			},
			'unSelectMsVariant': function () { ms$('input[value="pickup_advanced.point_11"]').prop('checked', false) },
			'selectMsVariant': function () { ms$('input[value="pickup_advanced.point_11"]').prop('checked', true) },
			'autocomplete': ['city'],
			'cityEl': '#checkout_customer_main_city',
			'createOrderFlag': function () { return ms$('input[value="pickup_advanced.point_11"]').is(':checked') },
			'order': {
			  'recipient_first_name': function () { return ms$('#checkout_customer_main_firstname').val() },
			  'recipient_phone': function () { return ms$('#checkout_customer_main_telephone').val() },
			  'recipient_comment': function () { return ms$('#checkout_customer_main_comment').val() + ms$('#checkout_customer_main_address_1').val() != '' ? ' _Адрес:' + ms$('#checkout_customer_main_address_1').val() + '_' : 'нет адреса' },
			  //'deliverypoint_index': function () { return ms$('#checkout_customer_main_postcode').val() },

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

			  'order_items': function () {
				var items = [];
				<?php foreach ($this->cart->getProducts() as $item) : ?>
				items.push({
				  'orderitem_name': '<?php echo $item['name'] ?>',
				  'orderitem_quantity': <?php echo $item['quantity'] ?>,
				  'orderitem_cost': <?php echo $item['price'] ?>
				});
				<?php endforeach; ?>
				return items;
			  }
			},
			'runOrderCreation': function () { ms$('a#simplecheckout_button_confirm').trigger('click') }
		})
    })
</script>
```

В файле /catalog/controller/checkout/simplecheckout_shipping.php
принимаем цену доставки:
```php
if ($this->request->server['REQUEST_METHOD'] == 'POST' && !empty($this->request->post['shipping_method_checked'])) {
            $shipping = explode('.', $this->request->post['shipping_method_checked']);
            
			if (isset($this->data['shipping_methods'][$shipping[0]]['quote'][$shipping[1]])) {
                $this->data['checked_code'] = $this->request->post['shipping_method_checked'];
            }
			
			if(!empty($this->request->post['ms_delivery_cost'])){ //принимаем цену тут 
				$this->data['shipping_methods']['pickup_advanced']['quote']['point_11']['cost'] = $this->request->post['ms_delivery_cost'];
				$this->data['shipping_methods']['pickup_advanced']['quote']['point_11']['text'] = $this->request->post['ms_delivery_cost'].' р.';
			}
        }
        
        if ($this->request->server['REQUEST_METHOD'] == 'POST' && isset($this->request->post['shipping_method'])) {
            $shipping = explode('.', $this->request->post['shipping_method']);
			
            if (isset($this->data['shipping_methods'][$shipping[0]]['quote'][$shipping[1]])) {
                $this->data['shipping_method'] = $this->data['shipping_methods'][$shipping[0]]['quote'][$shipping[1]];
               
                if (isset($this->request->post['shipping_method_current']) && $this->request->post['shipping_method_current'] != $this->request->post['shipping_method']) {
                    $this->data['checked_code'] = $this->request->post['shipping_method'];
                }
            }
			
			if(!empty($this->request->post['ms_delivery_cost'])){ //принимаем цену тут 
				$this->data['shipping_methods']['pickup_advanced']['quote']['point_11']['cost'] = $this->request->post['ms_delivery_cost'];
				$this->data['shipping_methods']['pickup_advanced']['quote']['point_11']['text'] = $this->request->post['ms_delivery_cost'].' р.';
			}
        }
```