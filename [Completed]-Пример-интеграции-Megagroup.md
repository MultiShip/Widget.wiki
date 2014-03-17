**cms**: Megagroup CMS.S3 3.38

### Добавленный код
Меню "Настройки"->"Шаблоны".
В шаблоне shop-cart.tpl сохраняем заказ с одними товарами:
```html
<div id="ms_errors"></div>
{literal}
<script type="text/javascript">var ms_cart = {/literal}{$products|@json_encode}{literal}</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2896&sid=2108&key=b46f8cdac86344ac0a089ab9dbedc850"></script>
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
      'totalItemsQuantity': function () { return {/literal}{$shop_cart->total_amount}{literal} },
      'cost': function () { return parseFloat({/literal}{$shop_cart->amount}{literal}) },
      'weight': function () { return 0 },
      'errorsEl': 'ms_errors',
      'onLoad': function () {
        ms$('a:contains("Оформить")').on('click', function (e) {
          e.preventDefault();
          mswidget.cartWidget.order.createOrder().done(function () {
            window.location.href = "/magazin/?mode=order"
          });
        })
      },
      'validateDelivery': false,
      'order': {
        'order_items': function () {
          var items = [];
          ms$.each(ms_cart, function (index, item) {
            items.push({
              'orderitem_name': item.product_name.replace(/\s+/g," "),
              'orderitem_quantity': item.amount,
              'orderitem_cost': parseFloat(item.product_price)
            });
          })
          return items;
        }
      }
    })
  })
</script>
{/literal}
```

В шаблоне shop-order.tpl дополняем заказ всем остальным:
```html
<div id="ms_errors"></div>
<div id="mswidget" class="ms-widget-modal"></div>
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2896&sid=2108&key=b46f8cdac86344ac0a089ab9dbedc850"></script>
<script type="text/javascript">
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
      'el': 'mswidget',
      'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },
      'totalItemsQuantity': function () { return {/literal}{$shop_cart->total_amount}{literal} },
      'cost': function () { return parseFloat({/literal}{$shop_cart->amount}{literal}) },
      'weight': function () { return 0 },
      'errorsEl': 'ms_errors',
      'onDeliveryChange': function (delivery) {
        if (delivery) {
          ms$('#ms_delivery').after('<div id="ms_description">' + mswidget.cartWidget.view.helper.getDeliveryDescription(delivery) + '</div>');
          mswidget.cartWidget.close();
        } else {
          ms$('#ms_description').remove()
        }
      },
      'onLoad': function () {
        ms$("#ms_check").on("click", function(){
          if(ms$(this).is(":not(:checked)")) 
            mswidget.cartWidget.setDeliveryVariant(null);
          else
            mswidget.cartWidget.open();
        });
      },
      'order': {
        'recipient_first_name': function () { return ms$('[name="field_a"]').val().split(' ')[0] },
        'recipient_last_name': function () { return ms$('[name="order_fio"]').val() },
        'recipient_phone': function () { return ms$('[name="order_phone"]').val() },
        'recipient_email': function () { return ms$('[name="order_email"]').val() },
        'recipient_comment': function () { return ms$('[name="order_note"]').val() + ' _Адрес: ' + ms$('[name="order_address"]').val() + '_' },
        'order_payment_method': function () { return 1 }
      },
      'autocomplete': ['city'],
      'cityEl': '#ms_city',
      'unSelectMsVariant': function () { ms$('#ms_check').prop('checked', false) },
      'createOrderFlag': function () { return ms$('#ms_check').is(':checked') },
      'runOrderCreation': function () { ms$('[type="submit"]').trigger('click') }
    })
  })
</script>
{/literal}
```
И добавляем код подтверждения заказа:
```html
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2896&sid=2108&key=b46f8cdac86344ac0a089ab9dbedc850"></script>
<script type="text/javascript">
  mswidget.ready(function(){
    mswidget.initCartWidget({
      'onLoad': function () {
        mswidget.cartWidget.order.confirmOrder({'order_num':{/literal}{$order.order_number}{literal}})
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
{/literal}
```