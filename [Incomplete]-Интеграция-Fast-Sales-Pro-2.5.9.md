**cms**: Fast-Sales Pro 2.5.9

### Изменения в админ. панели
Добавляем способ доставки:
![](http://i.imgur.com/I0462m4.jpg)

### Добавленный код
В файле /templates/customer/<тема сайта>/cart/user_data.html добавляем блок (примерно под заголовком, чтобы красиво):
```html
<div id="ms_errors"></div>
```

В файле /templates/customer/<тема сайта>/cart/ship_and_pay.html редактируем отображение способов доставки:
```smarty
<input type="radio" name="shipping_id" value="{$shipping_id}" id="sv-shipping-id-{$shipping_id}"
	{if not $smarty.session.cart.shipping.id}
		{if $smarty.foreach.shippings.first}checked="checked"{/if}
	{else}
		{if $smarty.session.cart.shipping.id eq $shipping_id} checked="checked"{/if}
	{/if} 
	{if $shipping_id ne "s_31"}  {* s_31 - id нашего варианта доставки *}
		onclick="CartSetShipping(this.value, true);" 
	{else}
		data-mswidget-open
	{/if} />
```
Так же обратим внимание на скрытые поля, в которые передаются стоимость и название доставки (что очень удобно - не нужно создавать свои):
```html
<div class="hidden" id="sv-shipping-{$shipping_id}-cost">{$shipping.cost}</div>
<div class="hidden" id="sv-shipping-{$shipping_id}-raw-cost">{$shipping.raw_cost}</div>
<div class="hidden" id="sv-shipping-{$shipping_id}-caption">{$shipping.caption}</div>
```

В файле /templates/customer/<тема сайта>/cart/products.html прежде всего вынесем данные из smarty-переменной $products в java-переменную msProds (т.к. $products недоступна в главном шаблоне, а $smarty.session.cart содержит не те цены товаров, что нам нужны):
```smarty
<script type="text/javascript">
var msProds = [];
{foreach from=$products item=product}
msProds.push({$product|@json_encode});
{/foreach}
</script>
```

В файле /templates/customer/<тема сайта>/cart/cart.html добавим блок:
```html
<div id="mswidget" class="ms-widget-modal"></div>
```
Затем подменим кнопку отправки заказа:
```smarty
<span class="sv-cart-not-pay-button" style="display:none;">  {*оригинальная кнопка, ее прячем*}
	{include file="_system_/button.html" js="CartOnCheckout();" title="`$LABEL.link_go_checkout` &rarr;"}
</span>
<span class="sv-cart-not-pay-button">  {*кнопка-ниндзя*}
	{include file="_system_/button.html" title="`$LABEL.link_go_checkout` &rarr;" id="ms_button"}
</span>
```

Тут же скрипт всего виджета:
```javascript
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>   
<script type="text/javascript">
	mswidget.ready(function(){
	  mswidget.initCartWidget({
		'getCity': function () {
          var city = ms$('#sv-customer-city').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },
		'el': 'mswidget',
		'errorsEl': 'ms_errors',
		'length': 10,
        'width': 10,
        'height': 10,
		'totalItemsQuantity': function () { return {/literal}{$smarty.session.cart.qty}{literal} },
		'weight': function () { return {/literal}{$smarty.session.cart.total_weight}{literal} },
		'cost': function () { return {/literal}{$smarty.session.cart.discounted_raw_sum}{literal} },
		'onDeliveryChange': function (delivery) {
          if (delivery) {
            ms$('label[for="sv-shipping-id-s_31"]').text('Доставка Multiship: ' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			ms$('#sv-shipping-s_31-cost').text(delivery.cost_with_rules + ',00 р.');
			ms$('#sv-shipping-s_31-raw-cost').text(delivery.cost_with_rules);
			ms$('#sv-shipping-s_31-caption').text(ms$('label[for="sv-shipping-id-s_31"]').text());
			ms$('#sv-shipping-id-s_31').closest('td').siblings('td').eq(2).text(delivery.days);
			ms$('#sv-shipping-id-s_31').closest('td').siblings('td').eq(1).text(ms$('#sv-shipping-s_31-cost').text());
            mswidget.cartWidget.close();
			CartSetShipping('s_31', true);
          } else {
            ms$('label[for="sv-shipping-id-s_31"]').text('Доставка Multiship');
			ms$('#sv-shipping-id-s_31').closest('td').siblings('td').eq(2).text('Не задана');
			ms$('#sv-shipping-id-s_31').closest('td').siblings('td').eq(1).text('0,00 р.');
          }
        },
		'onLoad': function () {
		  ms$('#ms_button').attr('data-mswidget-createorder', 1);
		  ms$('#sv-shipping-id-s_31').prop('checked', false);
          ms$(document).on('click', 'input:radio[name="shipping_id"]', function () {
            if (ms$(this).not('#sv-shipping-id-s_31')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });
		  if('{/literal}{$order_id}{literal}' != ''){
			mswidget.cartWidget.order.confirmOrder({'order_num': '{/literal}{$order_id}{literal}'})
              .done(function (data) {
                if (data.status == 'ok') {
                  console.log('Заказ создан успешно. ', data)
                } else {
                  console.log('При создании заказа были ошибки.', data)
                }
              });
		  }
		},
		'unSelectMsVariant': function () { ms$('#sv-shipping-id-s_31').prop('checked', false) },
		'selectMsVariant': function () { ms$('#sv-shipping-id-s_31').prop('checked', true) },
		'createOrderFlag': function () { return ms$('#sv-shipping-id-s_31').is(':checked') },
		'order': {
          'recipient_first_name': function () { return ms$('input[name="first_name"]').val() || 'anonimous' },
          'recipient_last_name': function () { return ms$('input[name="last_name"]').val() || '-'},
          'recipient_phone': function () { return ms$('input[name="phone"]').val() },
          'recipient_email': function () { return ms$('input[name="email"]').val() },
		  'recipient_comment': function () { return ms$('input[name="sv-order-comment-textarea"]').val() || '' + '_Адрес: ' + ms$('input[name="address"]').val() + '_' },
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('#sv-payment-id-1002').is(':checked') || ms$('#sv-payment-id-1003').is(':checked')) {
              orderPaymentMethod = CASH;
            } else {
              orderPaymentMethod = PREPAID;
            }
            return orderPaymentMethod
          },
          'order_items': function () {
            var items = [];
			var discount = 0;
			if('{/literal}{$smarty.session.cart.discount_per}{literal}' != '0'){  //тут учитываем глобальную скидку
				discount = parseFloat('{/literal}{$smarty.session.cart.discount_per}{literal}' / 100);
			}
			if(typeof msProds != 'undefined'){
				ms$.each(msProds, function(index, prod){
					items.push({
					  'orderitem_name': prod.data.caption,
					  'orderitem_quantity': prod.qty,
					  'orderitem_cost': (prod.data.raw_price - prod.data.raw_price * discount)
					});
				});
			}
            return items;
          }
        },
		'runOrderCreation': function () { CartOnCheckout(); }
	  })
	})
</script>
{/literal}
```