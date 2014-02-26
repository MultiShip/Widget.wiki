**cms**: Drupal 6 + Ubercart 2

### Изменения в админ. панели
Добавляем способ доставки:
![](http://i.imgur.com/VO9HrNf.jpg)

В "Условных действиях" находим наш вариант:
![](http://i.imgur.com/YyfzbQ2.jpg)

И настраиваем, чтобы он отображался только в России:
![](http://i.imgur.com/TgUf7An.jpg)

### Добавленный код
В файле /modules/ubercart/shipping/uc_quote/uc_quote.js
редактируем отображение вариантов доставок:
```javascript
item = "<input type=\"hidden\" name=\"rate[" + i + "]\" value=\"" + data[i].rate + "\" />"
            + "<label class=\"option\">"
            + "<input type=\"radio\" class=\"form-radio\" name=\"quote-option\" value=\"" + i + "\" " + (label == "Доставка MultiShip" ? "data-mswidget-open" : "") + "/>"
            + label + ": " + data[i].format + "</label>";
```

В каталоге /themes/<тема сайта>/ 
создадим копию шаблона page.tpl.php, которая будет отображаться только в cart/checkout - 
page-cart-checkout.tpl.php

В этом шаблоне внесем блок ошибок валидации заказа перед формой:
```html
<div id="content-content" class="content-content">
	<div id="ms_errors"></div> <!--вот этот блок-->
        <?php print $content; ?>
        <?php print $feed_icons; ?>
</div><!-- /content-content -->
```
Здесь будет и весь остальной код виджета:
```javascript
<div id="mswidget" class="ms-widget-modal"></div>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
<script type="text/javascript">
    mswidget.ready(function(){
	  function setCookie (name, value) {  //функция на запись куки
		  var date = new Date();
		  date.setTime(date.getTime() + (24 * 60 * 60 * 1000));
		  var expires = "; expires=" + date.toGMTString();
		document.cookie = name + "=" + value + expires + "; path=/";
	  }
	  function getCookie (c_name) {  //функция на чтение куки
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
		'getCity': function () {
          var city = ms$('#edit-panes-delivery-delivery-city').val();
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
		'totalItemsQuantity': function () { return <?php echo uc_cart_get_total_qty();?> },
		'weight': function () { return (<?php echo uc_cart_get_total_qty();?> * 0.5) },
        'cost': function () { var cost = 0;
			<?php foreach (uc_cart_get_contents() as $item): ?>
				cost += <?php echo ($item->price * $item->qty); ?>;
			<?php endforeach; ?>
			return cost;
		},
		'onLoad': function () {
		  ms$('#edit-continue').hide()
            .after("<input type='button' id='ms_button' value='Продолжить оформление' class='form-submit' style='font-size:116.7%;padding:9px;' data-mswidget-createorder>");  
            //тут прячем оригинальную кнопку сабмита и подменяем нашей ниндзя-кнопкой
          ms$(document).on('click', 'input:radio[name="quote-option"]', function () {
            if (ms$(this).not('[value="flatrate_13---0"]')) {
              mswidget.cartWidget.setDeliveryVariant(null);
			  setCookie('msFlag', 0);
            }
          })
		  if(document.URL.indexOf('review') != -1){
            //здесь череда костылей на изменение нашей цены доставки на "убедись-что-все-правильно-ввел"-странице
		    if(ms$('td.title-col').eq(-2).text().indexOf('MultiShip') != -1){
			  ms$('.uc-price').eq(-2).text(mswidget.cartWidget.order.data.order_delivery_cost + '.00 руб.');
			  ms$('.uc-price').eq(-4).text(mswidget.cartWidget.order.data.order_delivery_cost + '.00 руб.');
			  var oldPrice = parseFloat(ms$('.uc-price').last().text().replace(/[^0-9]/g, ''))/100;
			  var newPrice = oldPrice + mswidget.cartWidget.order.data.order_delivery_cost;
			  ms$('.uc-price').last().text(newPrice.toString().replace(/(\d)(?=(\d\d\d)+([^\d]|$))/g, '$1,') + '.00 руб.');
			}
		  }
		  if(document.URL.indexOf('complete') != -1 && getCookie('msFlag') == 1){
           // тут отправка заказа в ЛК (для того и нужен записываемый в куки msFlag)
			mswidget.cartWidget.order.confirmOrder({'order_num': ms$('p').first().text().replace(/[^0-9]/g, '') })
              .done(function (data) {
                if (data.status == 'ok') {
                  console.log('Заказ создан успешно. ', data)
                } else {
                  console.log('При создании заказа были ошибки.', data)
                }
              });
		  }
        },
		'onDeliveryChange': function (delivery) {
          if (delivery) {
            ms$('[value="flatrate_13---0"]')[0].nextSibling.data = 'Доставка MultiShip: ' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
			ms$('[name="rate[flatrate_13---0]"]').val(delivery.cost_with_rules);
			setTaxCallbacks();  // эта и следующая функции из уберкарта, для отобажения цены доставки при ajax-запросах 
            //(печально, что в конечном итоге они оказываются бесполезны, цена в админку уходит неизмененная)
			set_line_item("shipping", "Доставка MultiShip", delivery.cost_with_rules, 1, 1);
			setCookie('msFlag', 1);
            mswidget.cartWidget.close();
          } else {
            ms$('[value="flatrate_13---0"]')[0].nextSibling.data = 'Доставка MultiShip: 0.00 руб.';
			setCookie('msFlag', 0);
          }
        },
		'unSelectMsVariant': function () { ms$('[value="flatrate_13---0"]').prop('checked', false) },
		'selectMsVariant': function () { ms$('[value="flatrate_13---0"]').prop('checked', true) },
		'autocomplete': ['city'],
		'cityEl': '#edit-panes-delivery-delivery-city',
		'createOrderFlag': function () { return ms$('[value="flatrate_13---0"]').is(':checked') },
		'order': {
          'recipient_first_name': function () { return ms$('#edit-panes-delivery-delivery-first-name').val() },
          'recipient_last_name': function () { return ms$('#edit-panes-delivery-delivery-last-name').val() },
          'recipient_phone': function () { return ms$('#edit-panes-delivery-delivery-phone').val() },
          'recipient_comment': function () { return ms$('#edit-panes-comments-comments').val() + '_Адрес: ' + (ms$('#edit-panes-delivery-delivery-street1').val() != '' ? ms$('#edit-panes-delivery-delivery-street1').val() : '') + '_' },
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('#edit-panes-payment-payment-method-cod').is(':checked')) {
              orderPaymentMethod = CASH;
            } else {
              orderPaymentMethod = PREPAID;
            }
            return orderPaymentMethod
          },
          'order_items': function () {
            var items = [];
			<?php foreach (uc_cart_get_contents() as $item): ?>
			  items.push({
				'orderitem_name': '<?php echo $item->title; ?>',
				'orderitem_quantity': <?php echo $item->qty; ?>,
				'orderitem_cost': <?php echo $item->price; ?>
              });
			<?php endforeach; ?>
            return items;
          }
        },
		'runOrderCreation': function () { 
			if (mswidget.cartWidget.selectedDelivery){
          //т.к. цена доставки в админку не передается, записываем ее в коммент заказа при сабмите
				ms$('#edit-panes-comments-comments').text(ms$('#edit-panes-comments-comments').text() + ' _MultiShip, стоимость доставки: ' + mswidget.cartWidget.selectedDelivery.cost_with_rules + ' руб._');
			}
			ms$('#edit-continue').trigger('click') 
		}
	  })
    })
</script>
```