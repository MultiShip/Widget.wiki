**cms**: PrestaShop 1.5.4.1

### Изменения в админ. панели
Добавляем способ доставки:
![](http://i.imgur.com/hngjyIE.jpg)

И добавляем к нему диапазон веса и цен:
![](http://i.imgur.com/qm13DJ0.jpg)
![](http://i.imgur.com/sYrqL7C.jpg)

### Добавленный код
В файле themes/<тема сайта>/order-carrier.tpl добавляем:
```html
<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal"></div>
<input type="hidden" name="ms_cost" id="ms_cost" />
```
Подменяем кнопку:
```html
<input type="submit" name="processCarrier" value="{l s='Next'} &raquo;" class="exclusive next" style="display:none;"/> <!--оригинальная-->
			<input type="button" value="{l s='Next'} &raquo;" class="exclusive next" data-mswidget-createorder/> <!--наша-->
```
И вносим остальной код:
```html
{literal}
<style>
.ms-widget-modal{
	font-weight: normal !important;
	font-family: Arial, sans-serif !important;}
</style>
<script type="text/javascript">
	var ms_recipient = {/literal}{$address_list.0|json_encode}{literal};
	var ms_cart = {/literal}{$product_list|json_encode}{literal};
	var ms_qty = {/literal}{$products_qty}{literal};
	var ms_recipient_email = {/literal}{$customer_email|json_encode}{literal};
</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
<script type="text/javascript">
	function setCookie (name, value) {
        var date = new Date();
        date.setTime(date.getTime() + (24 * 60 * 60 * 1000));
        var expires = "; expires=" + date.toGMTString();
        document.cookie = name + "=" + value + expires + "; path=/";
    }
    mswidget.ready(function(){
		ms$('.delivery_option_title:contains("MultiShip")').closest('tr').find('input').attr('data-mswidget-open', '').prop('checked', false);
		ms$('.delivery_option_title:contains("MultiShip")').closest('tr').find('.delivery_option_price').text('--');
		setCookie('msDelivery', '0');
		mswidget.initCartWidget({
			'getCity': function () {
				var city = ms_recipient.city;
				if (city) {
					return {value: city};
				} else {
					return false;
				}
			},
			'el': 'mswidget',
			'length': 30,
			'width': 30,
			'height': 10,
			'totalItemsQuantity': function () { return ms_qty },
			'weight': function () { return ms_qty * 1 },
			'cost': function () {
				var cost = 0;
				ms$.each(ms_cart, function (index, item) {
					cost += item.total_wt;
				})
				return cost;
			},
			'onDeliveryChange': function (delivery) {
				if (delivery) {
					ms$('.delivery_option_title:contains("MultiShip")').siblings('div').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
					ms$('.delivery_option_title:contains("MultiShip")').closest('tr').find('.delivery_option_price').text(delivery.cost_with_rules + 'р');
					ms$('#ms_cost').val(delivery.cost_with_rules);
					setCookie('msDelivery', '1');  // флаг, что заказ создан с нашей доставкой (для проверки на странице подтверждения)
					mswidget.cartWidget.close();
				} else {
					ms$('.delivery_option_title:contains("MultiShip")').siblings('div').text('Выберите вариант доставки');
					ms$('.delivery_option_title:contains("MultiShip")').closest('tr').find('.delivery_option_price').text('--');
					ms$('#ms_cost').val('');
					setCookie('msDelivery', '0');
				}
			},
			'onLoad': function () {
				ms$(document).on('click', 'input.delivery_option_radio', function () {
					if (ms$(this).not('[data-mswidget-open]')) {
						mswidget.cartWidget.setDeliveryVariant(null);
					}
				})
			},
			'unSelectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', false) },
			'selectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', true) },
			'order': {
				'recipient_first_name': function () { return ms_recipient.firstname },
				'recipient_last_name': function () { return ms_recipient.lastname },
				'recipient_phone': function () { return ms_recipient.phone },
				'recipient_email': function () { return ms_recipient_email },
				'recipient_comment': function () { return '_Адрес:' + ms_recipient.address1 + '_' },
				'order_items': function () {
					var items = [];
					ms$.each(ms_cart, function (index, item) {
						items.push({
						  'orderitem_name': item.name,
						  'orderitem_quantity': item.quantity,
						  'orderitem_cost': item.price_wt
						});
					})
					return items;
				}
			},
			'errorsEl': 'ms_errors',
			'createOrderFlag': function () { return ms$('[data-mswidget-open]').is(':checked') },
			'runOrderCreation': function () { ms$('input[name="processCarrier"]').trigger('click') } 
		})
    })
</script>
{/literal}
```

В файле themes/<тема сайта>/order-confirmation.tpl добавляем:
```html
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=785&sid=441&key=1d1600895fb51245ce919c3c42588cec"></script>
<script type="text/javascript">
    mswidget.ready(function(){
		function getCookie (c_name) {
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
		}
		mswidget.initCartWidget({
			'errorsEl': 'ms_errors',
			'validateDelivery': false,
			'order': {
				'order_payment_method': function () {
					var CASH = 1,
						PREPAID = 3;
					var orderPaymentMethod;
					if (document.location.search.indexOf('id_module=95') != -1) {
					  orderPaymentMethod = CASH;
					} else {
					  orderPaymentMethod = PREPAID;
					}
					return orderPaymentMethod
				},
			},
			'onLoad': function () {
				mswidget.cartWidget.order.createOrder();
				if(getCookie('msDelivery') == '1'){
					mswidget.cartWidget.order.confirmOrder({'order_num': {/literal}{$id_order}{literal}})
					  .done(function (data) {
						if (data.status == 'ok') {
						  console.log('Заказ создан успешно. ', data)
						} else {
						  console.log('При создании заказа были ошибки.', data)
						}
					  });
				}
			}
		})
    })
</script>
{/literal}
```
Здесь так же нужен контейнер ошибок:
```html
<div id="ms_errors"></div>
```

В файле override/controllers/front/OrderController.php реализуем передачу необходимых данных в шаблон страницы доставки:
```php
public function initContent()
	{
		parent::initContent();
		$this->context->smarty->assign('product_list', $this->context->cart->getProducts());
		$this->context->smarty->assign('products_qty', $this->context->cart->nbProducts());
		$this->context->smarty->assign('customer_email', $this->context->customer->email);
	}
```

Для перехвата цены в файле override/classes/Cart.php добавим:
```php
public function getPackageShippingCost($id_carrier = null, $use_tax = true, Country $default_country = null, $product_list = null, $id_zone = null)
	{
		$shipping_cost = parent::getPackageShippingCost($id_carrier, (int)$with_taxes, null, $products);
		if(isset($_POST['ms_cost']) && !empty($_POST['ms_cost']))
		{
			$shipping_cost = $_POST['ms_cost'];
		}
		return $shipping_cost;
	}
```