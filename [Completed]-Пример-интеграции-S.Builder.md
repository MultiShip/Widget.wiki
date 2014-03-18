**cms**: S.Builder 4.1

В силу особенностей данной CMS все изменения в шаблонах проводятся в панели администратора.
Так же в данном примере виджет применяется только к стандартной корзине (не к "быстрой") и только к заказу от физического лица.

### Добавленный код
В админке по пути "Меню разработчика"->"Макеты дизайна компенента"->"Заказы"->"Форма заказа" находим шаблон "Форма заказа для ФЛ" (для физ. лица) и добавляем:
```html
<div id="ms_errors"></div>
```
и заменяем кнопку отправки заказа:
```html
<input type='submit' value='Оформить заказ' class="btn btn1" style="display:none" id="orderSubm" /> <!--оригинальная-->
<input type='button' value='Оформить заказ' class="btn btn1" style="display:inline" id="ms_button" data-mswidget-createorder/> <!--наша-->
```

Там же находим общий шаблон корзины и вставляем весь код виджета:
```html
<div id="mswidget" class="ms-widget-modal"></div>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2569&sid=1678&key=cab95f826e6fa33d028f89b2b9fef920"></script>
<script type="text/javascript">
    mswidget.ready(function(){
	$(document).ajaxComplete(function () {  
//т.к. варианты доставки подгружаются аяксом, а доступа к исходникам мы не имеем, приходится менять атрибуты на лету
		$('#deliverySelect label:contains("MultiShip")').find('input').attr('data-mswidget-open', '1');
		if($('[data-mswidget-open]').length > 0){
			$('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data = 'выберите вариант) ';
		}
	});
        mswidget.initCartWidget({
            'getCity': function () {
                var city = ms$('#user_f_27').val();
                if (city) {
                    return {value: city};
                } else {
                    return false;
                }
            },
            'el': 'mswidget',
            'length': 40,
            'width': 40,
            'height': 30,
            'totalItemsQuantity': function () { return {COUNT_GOODS} },
            'weight': function () { return {COUNT_GOODS}*4 },
            'cost': function () { return {TOVAR_SUM} },
            //'setCity': function (city, region) { ms$('#user_f_27').val(city + ', ' + region) },
            'onDeliveryChange': function (delivery) {
                if (delivery) {
                    ms$('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery) + ') ';
		            ms$('#user_f_48').val(delivery.cost_with_rules);
		            ms$('[data-mswidget-open]').closest('label').find('span').eq(0).text(delivery.cost_with_rules);
                    mswidget.cartWidget.close();
                } else {
                    ms$('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data =  'выберите вариант) ';
                }
            },
            'onLoad': function () {
                ms$(document).on('click', 'input:radio', function () {
                    if (ms$(this).not('[data-mswidget-open]')) {
                        mswidget.cartWidget.setDeliveryVariant(null);
                    }
                });
            },
            'unSelectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', false) },
            'selectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', true) },
            'autocomplete': ['city', 'street', 'index'],
            'cityEl': '#user_f_27',
            'streetEl': '#user_f_20',
            'houseEl': '#user_f_21',
            'indexEl': '#user_f_26',
            'createOrderFlag': function () { return ms$('[data-mswidget-open]').is(':checked') },
            'order': {
                'recipient_first_name': function () { return ms$('#user_f_14').val() },
                'recipient_last_name': function () { return ms$('#user_f_14').val() },
                'recipient_phone': function () { return ('+7' + ms$('#code').val() + ms$('#number').val()) },
                'deliverypoint_street': function () { return ms$('#user_f_20').val() },
                'deliverypoint_house': function () { return ms$('#user_f_21').val() },
                'deliverypoint_index': function () { return ms$('#user_f_26').val() },
                'recipient_comment': function () { return ms$('#user_f_24').val() },
                'order_payment_method': function () {
                    var CASH = 1, PREPAID = 3;
                    var orderPaymentMethod;
                    if (ms$('#user_f_8').val() == 6) {
                        orderPaymentMethod = CASH;
                    } else {
                        orderPaymentMethod = PREPAID;
                    }
                    return orderPaymentMethod
                },
                'order_items': function () {
                    var items = [];
                    for (i = 0; i < {COUNT_POSITIONS}; i++) {
                        items.push({
                            'orderitem_name': $('td.p-name').eq(i).find('a').text(),
                            'orderitem_quantity': parseInt($('td.p-count').eq(i).find('input').val()),
                            'orderitem_cost': parseFloat($('td.p-price').eq(i).text().replace(/\D+/, ''))
                        });
                    }
                    return items;
                }
            },
            'errorsEl': 'ms_errors',
            'runOrderCreation': function () { ms$('#orderSubm').trigger('click') }
        })
    })
</script>
```

Для отправки заказа в MS по пути "Меню разработчика"->"Макеты дизайна компенента"->"Заказы"->"Вывод выбранного заказа" в шаблоне "Заказ успешно отправлен (ФЛ)" пропишем:
```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2569&sid=1678&key=cab95f826e6fa33d028f89b2b9fef920"></script>
<script type="text/javascript">
    mswidget.ready(function(){
        mswidget.initCartWidget({
            'onLoad': function () {
                      mswidget.cartWidget.order.confirmOrder({'order_num': {ID}})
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

Наконец, нам нужно добавить наш вариант доставки. Для этого в "Меню разработчика"->"Справочники" в разделе "Регионы" для каждого региона (да, это утомительно) нужно создать вариант доставки "Доставка MultiShip".

Для "быстрого заказа":  
"Меню разработчика"->"Макеты дизайна компенента"->"Каталог товаров"->"Вывод выбранного товара", шаблон "Карточка товара":
```html
<div id="mswidget" class="ms-widget-modal"></div>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2569&sid=1678&key=cab95f826e6fa33d028f89b2b9fef920"></script>
<script>
    $(document).on('change', '#region',function(){
        mswidget.ready(function(){
            $(document).ajaxComplete(function () {
                $('#deliverySelect label:contains("MultiShip")').find('input').attr('data-mswidget-open', '1');
                if($('[data-mswidget-open]').length > 0){
                    $('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data = 'выберите вариант) ';
                }
            });
            mswidget.initCartWidget({
                'getCity': function () {
                    var city = ms$('#user_f_27').val();
                    if (city) {
                        return {value: city};
                    } else {
                        return false;
                    }
                },
                'el': 'mswidget',
                'length': 40,
                'width': 40,
                'height': 30,
                'totalItemsQuantity': function () { return 1 },
                'weight': function () { return 4 },
                'cost': function () { return {PRICE_1} },
                'setCity': function (city, region) { ms$('#user_f_27').val(city + ', ' + region) },
                'onDeliveryChange': function (delivery) {
                    if (delivery) {
                        ms$('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery) + ') ';
                        ms$('#user_f_48').val(delivery.cost_with_rules);
                        ms$('#delText').text('Стоимость заказа с доставкой - ' + ({PRICE_1} + delivery.cost_with_rules) + ' руб.');
                        ms$('[data-mswidget-open]').closest('label').find('span').eq(0).text(delivery.cost_with_rules);
                        mswidget.cartWidget.close();
                    } else {
                        ms$('[data-mswidget-open]').closest('label').find('span')[0].nextSibling.data =  'выберите вариант) ';
                    }
                },
                'onLoad': function () {
                    ms$(document).on('click', 'input:radio', function () {
                        if (ms$(this).not('[data-mswidget-open]')) {
                            mswidget.cartWidget.setDeliveryVariant(null);
                        }
                    });
                },
                'unSelectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', false) },
                'selectMsVariant': function () { ms$('[data-mswidget-open]').prop('checked', true) },
                'autocomplete': ['city'],
                'cityEl': '#user_f_27',
                'createOrderFlag': function () { return ms$('[data-mswidget-open]').is(':checked') },
                'order': {
                    'recipient_first_name': function () { return ms$('#user_f_14').val() },
                    'recipient_last_name': function () { return ms$('#user_f_14').val() },
                    'recipient_phone': function () { return ('+7' + ms$('#code').val() + ms$('#number').val()) },
                    'recipient_comment': function () { return ms$('#user_f_24').val() },
                    'order_payment_method': function () {
                        var CASH = 1, PREPAID = 3;
                        var orderPaymentMethod;
                        if (ms$('#user_f_8').val() == 6) {
                            orderPaymentMethod = CASH;
                        } else {
                            orderPaymentMethod = PREPAID;
                        }
                        return orderPaymentMethod
                    },
                    'order_items': function () {
                        var items = [];
                        items.push({
                            'orderitem_name': '{TITLE}',
                            'orderitem_quantity': 1,
                            'orderitem_cost': {PRICE_1}
                        });
                        return items;
                    }
                },
                'errorsEl': 'ms_errors',
                'runOrderCreation': function () { ms$('#quickOrder').trigger('click') }
            })
    })
})
</script>
```