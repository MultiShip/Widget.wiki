**cms**: ShopOS

### Подготовка

в папку **modules/shipping** добавлен модуль, добавляющий вариант доставки MultiShip, и обеспечивающий возможность сохранения описания и стоимости доставки в свойствах заказа. ([ссылка на модуль](http://yadi.sk/d/A8cAl27_HTzAU))

### Изменения в админ-панели

включен вариант доставки MultiShip (раздел "Модули доставки")
![](http://i.imgur.com/mALMnYq.png)

### Изменения в коде

* Добавлен код виджета на страницу выбора способа доставки для зарегистрированных пользователей (для выбора способа доставки)

файл **/checkout_shipping.php**

```php
//MultiShip
$osTemplate->assign('MULTISHIP_DATA', json_encode(array('session' => $_SESSION, 'order' => $order)));
//
```

файл **/themes/cleanshop/module/checkout_shipping.html**

```html
<!-- MultiShip -->
<script type="text/javascript">
  window.multishipData = {$MULTISHIP_DATA};
</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
{literal}
<script type="text/javascript">
  mswidget.ready(function () {
    var MS_RADIO_SEL = 'input:radio[value="multiship_multiship"]';
    mswidget.initCartWidget({
      //получить указанный пользователем город
      'getCity': function () {
        var city = multishipData.order.customer.city;
        if (city) {
          return {value: city};
        } else {
          return false;
        }
      },


      'onLoad': function () {
        //добавляем копию кнопки "Оформить заказ"
        var $submitButton = ms$('span.frt input.imgsub');
        var $newSubmitButton = ms$('<img />');
        $newSubmitButton.
            attr('data-mswidget-createorder', '').
            attr('src', $submitButton.attr('src')).
            attr('style', 'cursor:pointer;');
        $submitButton.before($newSubmitButton);
        $submitButton.hide();

        //при клике на вариант доставки MS открыть виджет
        ms$(document).on('click', MS_RADIO_SEL, function (e) {
          mswidget.cartWidget.open();
        });

        //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
        //в виджете
        ms$(document).on('click', '.shipping-table input:radio', function () {
          if (ms$(this).not(MS_RADIO_SEL)) {
            mswidget.cartWidget.setDeliveryVariant(null);
          }
        });

        ms$(MS_RADIO_SEL).prop('checked', false);
        ms$(MS_RADIO_SEL).closest('tr').find('span.cost em').text(' - ');

        var $form = ms$(MS_RADIO_SEL).closest('form');
        $form.append('<input type="hidden" name="multiship_description">');
        $form.append('<input type="hidden" name="multiship_cost">');
        $form.prepend('<br><div id="ms_errors"></div>')
      },

      'onDeliveryChange': function (delivery) {
        var $descriptionBlock = ms$(MS_RADIO_SEL).
            closest('tr').find('span.info');
        var $hiddenMsField = ms$('input[name="multiship_description"]');
        var $hiddenDeliveryCostField = ms$('input[name="multiship_cost"]');
        var $deliveryCost = ms$(MS_RADIO_SEL).closest('tr').find('span.cost em');

        window.MS_DELIVERY_DESC = window.MS_DELIVERY_DESC || $descriptionBlock.text();
        if (delivery) {
          var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
          $descriptionBlock.text(desc);
          $hiddenMsField.val(desc);
          $hiddenDeliveryCostField.val(delivery.cost_with_rules);
          $deliveryCost.text(delivery.cost_with_rules + ' р.');
          mswidget.cartWidget.close();
        } else if (window.MS_DELIVERY_DESC) {
          $descriptionBlock.text(window.MS_DELIVERY_DESC);
          $hiddenMsField.val('');
          $hiddenDeliveryCostField.val('');
          $deliveryCost.text(' - ');
        }
      },

      'order': {
      },

      //id элемента-контейнера
      'el': 'mswidget',

      'errorsEl': 'ms_errors',

      //габариты 1 единицы усредненного товара
      'length': 10,
      'width': 10,
      'height': 10,

      //общее количество товаров в корзине
      'totalItemsQuantity': function () {
        return multishipData.session.cart.qty;
      },

      //общий вес товаров в корзине
      'weight': function () {
        return multishipData.session.cart.weight || 1;
      },

      //общая стоимость товаров в корзине
      'cost': function () {
        return multishipData.session.cart.total;
      },

      //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
      //либо если createOrderFlag вернул false
      'runOrderCreation': function () {
        ms$('span.frt input.imgsub').click();
      },
      //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
      'createOrderFlag': function () {
        return ms$(MS_RADIO_SEL).is(':checked');
      },
      //снятие выбора с варианта доставки Multiship (настроенного в CMS)
      'unSelectMsVariant': function () {
        ms$(MS_RADIO_SEL).prop('checked', false)
      },
      //выбор варианта доставки Multiship (настроенного в CMS)
      'selectMsVariant': function () {
        ms$(MS_RADIO_SEL).prop('checked', true)
      }
    })
  })
</script>
{/literal}
<div id="mswidget" class="ms-widget-modal"></div>
<!-- -->
```

* Добавлен код виджета на страницу выбора способа доставки для незарегистрированных пользователей (для выбора способа доставки)

файл **/checkout_alternative.php**

```php
//MultiShip
$osTemplate->assign('MULTISHIP_DATA', json_encode(array('session' => $_SESSION, 'order' => $order)));
//
```

файл **/themes/cleanshop/module/checkout_alternative.html**

```html
<!-- MultiShip -->
<script type="text/javascript">
  window.multishipData = {$MULTISHIP_DATA};
</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
{literal}
<script type="text/javascript">
  mswidget.ready(function () {
    var MS_RADIO_SEL = 'input:radio[value="multiship_multiship"]';
    mswidget.initCartWidget({
      //получить указанный пользователем город
      'getCity': function () {
        var city = ms$('input#city').val();
        if (city) {
          return {value: city};
        } else {
          return false;
        }
      },

      'setCity': function (city, region) {
        ms$('input#city').val(city + ', ' + region);
      },


      'onLoad': function () {
        //добавляем копию кнопки "Оформить заказ"
        var $submitButton = ms$('span.frt input.imgsub');
        var $newSubmitButton = ms$('<img />');
        $newSubmitButton.
            attr('data-mswidget-createorder', '').
            attr('src', $submitButton.attr('src')).
            attr('style', 'cursor:pointer;');
        $submitButton.before($newSubmitButton);
        $submitButton.hide();

        //при клике на вариант доставки MS открыть виджет
        ms$(document).on('click', MS_RADIO_SEL, function (e) {
          mswidget.cartWidget.open();
        });

        //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
        //в виджете
        ms$(document).on('click', '.shipping-table input:radio', function () {
          if (ms$(this).not(MS_RADIO_SEL)) {
            mswidget.cartWidget.setDeliveryVariant(null);
          }
        });

        ms$(MS_RADIO_SEL).prop('checked', false);
        ms$(MS_RADIO_SEL).closest('tr').find('span.cost em').text(' - ');

        var $form = ms$(MS_RADIO_SEL).closest('form');
        $form.append('<input type="hidden" name="multiship_description">');
        $form.append('<input type="hidden" name="multiship_cost">');
        $form.prepend('<br><div id="ms_errors"></div>')
      },

      'onDeliveryChange': function (delivery) {
        var $descriptionBlock = ms$(MS_RADIO_SEL).
            closest('tr').find('span.info');
        var $hiddenMsField = ms$('input[name="multiship_description"]');
        var $hiddenDeliveryCostField = ms$('input[name="multiship_cost"]');
        var $deliveryCost = ms$(MS_RADIO_SEL).closest('tr').find('span.cost em');

        window.MS_DELIVERY_DESC = window.MS_DELIVERY_DESC || $descriptionBlock.text();
        if (delivery) {
          var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
          $descriptionBlock.text(desc);
          $hiddenMsField.val(desc);
          $hiddenDeliveryCostField.val(delivery.cost_with_rules);
          $deliveryCost.text(delivery.cost_with_rules + ' р.');
          mswidget.cartWidget.close();
        } else if (window.MS_DELIVERY_DESC) {
          $descriptionBlock.text(window.MS_DELIVERY_DESC);
          $hiddenMsField.val('');
          $hiddenDeliveryCostField.val('');
          $deliveryCost.text(' - ');
        }
      },

      'order': {
      },

      //id элемента-контейнера
      'el': 'mswidget',

      'errorsEl': 'ms_errors',

      //габариты 1 единицы усредненного товара
      'length': 10,
      'width': 10,
      'height': 10,

      //общее количество товаров в корзине
      'totalItemsQuantity': function () {
        return multishipData.session.cart.qty;
      },

      //общий вес товаров в корзине
      'weight': function () {
        return multishipData.session.cart.weight || 1;
      },

      //общая стоимость товаров в корзине
      'cost': function () {
        return multishipData.session.cart.total;
      },

      //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
      //либо если createOrderFlag вернул false
      'runOrderCreation': function () {
        ms$('span.frt input.imgsub').click();
      },
      //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
      'createOrderFlag': function () {
        return ms$(MS_RADIO_SEL).is(':checked');
      },
      //снятие выбора с варианта доставки Multiship (настроенного в CMS)
      'unSelectMsVariant': function () {
        ms$(MS_RADIO_SEL).prop('checked', false)
      },
      //выбор варианта доставки Multiship (настроенного в CMS)
      'selectMsVariant': function () {
        ms$(MS_RADIO_SEL).prop('checked', true)
      }
    })
  })
</script>
{/literal}
<div id="mswidget" class="ms-widget-modal"></div>
<!-- -->
```

* Добавлен код виджета на страницу подтверждения заказа (для сбора данных о заказе)

файл **/checkout_confirmation.php**

```php
//MultiShip
$osTemplate->assign('MULTISHIP_DATA', json_encode(array('session' => $_SESSION, 'order' => $order)));
//
```

файл **/themes/cleanshop/module/checkout_confirmation.html**

```html
<!-- MultiShip -->
<script type="text/javascript">
  window.multishipData = {$MULTISHIP_DATA};
</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
{literal}
<script type="text/javascript">
  mswidget.ready(function () {
    mswidget.initCartWidget({
      'onLoad': function () {
        //добавляем копию кнопки "Оформить заказ"
        var $submitButton = ms$('#checkout_confirmation input.imgsub');
        var $newSubmitButton = ms$('<img />');
        $newSubmitButton.
            attr('data-mswidget-createorder', '').
            attr('src', $submitButton.attr('src')).
            attr('style', 'cursor:pointer;');
        $submitButton.before($newSubmitButton);
        $submitButton.hide();

        ms$('.order-info-block').after('<br><div id="ms_errors"></div>');
      },

      'order': {
        'recipient_first_name': function () { return multishipData.order.customer.firstname},
        'recipient_last_name': function () { return multishipData.order.customer.lastname},
        'recipient_email': function () { return multishipData.order.customer.email_address},
        'recipient_phone': function () { return multishipData.order.customer.telephone},
        'recipient_comment': function () { return multishipData.order.customer.street_address},
        'order_items': function () {
          var items = [];
          ms$.each(multishipData.order.products, function (index, product) {
            var item = {};
            item.orderitem_name = product.name;
            item.orderitem_quantity = product.qty;
            item.orderitem_cost = product.price;
            items.push(item);
          });
          return items;
        },
        'order_payment_method': function () {
          var CASH = 1,
              PREPAID = 3;

          return CASH;
        }
      },

      'errorsEl': 'ms_errors',

      //габариты 1 единицы усредненного товара
      'length': 10,
      'width': 10,
      'height': 10,

      //общее количество товаров в корзине
      'totalItemsQuantity': function () {
        return multishipData.session.cart.qty;
      },

      //общий вес товаров в корзине
      'weight': function () {
        return multishipData.session.cart.weight || 1;
      },

      //общая стоимость товаров в корзине
      'cost': function () {
        return multishipData.session.cart.total;
      },

      //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
      //либо если createOrderFlag вернул false
      'runOrderCreation': function () {
        ms$('#checkout_confirmation input.imgsub').click();
      },
      //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
      'createOrderFlag': function () {
        return multishipData.order.info.shipping_class == 'multiship_multiship';
      },
      validateDelivery: false,
    })
  })
</script>
{/literal}
<!-- -->
```

* Добавлен код виджета на страницу успешного оформления заказа (для создания заказа в MultiShip)

файл **/checkout_success.php**

```php
//Multiship
$osTemplate->assign('MS_ORDER_NUM', $last_order);
//
```

файл **/themes/cleanshop/module/checkout_success.html**

```html
<!-- MultiShip -->
<script type="text/javascript">
  window.MS_ORDER_NUM = {$MS_ORDER_NUM};
</script>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>
{literal}
<script type="text/javascript">
  mswidget.ready(function () {
    mswidget.initCartWidget({
      'onLoad': function () {
        mswidget.cartWidget.order.confirmOrder({'order_num': MS_ORDER_NUM});
      }
    })
  });
</script>
{/literal}
<!-- -->
```
 







