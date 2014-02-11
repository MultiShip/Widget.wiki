CMS: [http://storeland.ru/](http://storeland.ru/) 
URL: [http://hartmann24.ru/](http://hartmann24.ru/)

Все изменения вносились через админку (**Сайт -> Редактор Шаблонов**)

* Шаблон **Оформление заказа**

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2205&sid=1441&key=933065f689343a8c3f9bf50531fd39d1"></script>  
{% IF ORDER_STAGE_NUM=1 %}
<script type="text/javascript">
mswidget.ready(function () {
  mswidget.initCartWidget({
    //габариты 1 единицы усредненного товара
    'length': 10,
    'width': 20,
    'height': 4,

    'onLoad': function () {  
      //добавляем копию кнопки "Оформить заказ"
      var $submitButton = ms$('button:submit');
      var $newSubmitButton = ms$('<input type="button" data-mswidget-createorder value="'+$submitButton.text()+'" class="'+$submitButton.attr('class')+'">');
      $submitButton.before($newSubmitButton);
      $submitButton.hide();
    },
//необходимые для создания заказа поля
//возможно указывать и другие поля, см. объект Order в MultiShip SDK
    'order': {
      'recipient_first_name': function () {
        return ms$('#contactPerson').val();
      },
      'recipient_phone': function () {
        return ms$('#contactPhone').val();
      },
      'recipient_email': function () {
        return ms$('#contactEmail').val();
      }
    },
    //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
    //либо если createOrderFlag вернул false
    'runOrderCreation': function () { ms$('button:submit').click() },
    //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
    'createOrderFlag': function () {
      return true;
    },
    'weight': function () { return 1;},
    'totalItemsQuantity': function () { 
      var totalQty = 0;
      var items = mswidget.cartWidget.order.data['order_items'];
      for (var i = 0; i < items.length; i++) {
        totalQty += items[i]['orderitem_quantity'];
      }
      return totalQty;
    },
    'validateDelivery': false,
    'errorsEl': 'ms_errors',
  })
});
</script>
{%ENDIF%}
{% IF ORDER_STAGE_NUM=2 %}
<script type="text/javascript">
mswidget.ready(function () {
  var MS_RADIO_ID = 'deliveryId233060';
  var ADDRESS_ID = 'deliveryAddress';
  var COMMENT_ID = 'deliveryComment';
  mswidget.initCartWidget({
    //получить указанный пользователем город
    'getCity': function () {
      var city = ms$('#deliveryCity').val();
      if (city) {
        return {value: city};
      } else {
        return false;
      }
    },

    'setCity': function (city, region) {
      ms$('#deliveryCity').val(city + ', ' + region);
    },
    
    //id элемента-контейнера
    'el': 'mswidget',

    //габариты 1 единицы усредненного товара
    'length': 10,
    'width': 20,
    'height': 4,

    //общее количество товаров в корзине
    'totalItemsQuantity': function () {
      var totalQty = 0;
      var items = mswidget.cartWidget.order.data['order_items'];
      for (var i = 0; i < items.length; i++) {
        totalQty += items[i]['orderitem_quantity'];
      }
      return totalQty;
    },

    //общий вес товаров в корзине
    'weight': function () {
      return 1;
    },

    //общая стоимость товаров в корзине
    'cost': function () {
      var cost = parseFloat(ms$('.cartSum span.num').first().text().replace(/\D+/, ''));
      return cost;
    },

    'onLoad': function () {    
      //добавляем копию кнопки "Оформить заказ"
      var $submitButton = ms$('button:submit');
      var $newSubmitButton = ms$('<input type="button" data-mswidget-createorder value="'+$submitButton.text()+'" class="'+$submitButton.attr('class')+'">');
      $submitButton.before($newSubmitButton);
      $submitButton.hide();

      //при клике на вариант доставки MS открыть виджет
      ms$(document).on('click', '#' + MS_RADIO_ID, function (e) {
        mswidget.cartWidget.open();
      });

      //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
      //в виджете
      ms$(document).on('click', '.orderStageDeliveryListTable input:radio', function () {
        if (ms$(this).not('#' + MS_RADIO_ID)) {
          mswidget.cartWidget.setDeliveryVariant(null);
        }
      });

      ms$('#' + MS_RADIO_ID).prop('checked', false);
    },
    'onDeliveryChange': function (delivery) {
      var $descriptionBlock = ms$('[for="' + MS_RADIO_ID + '"]').find('.htmlDataBlock');
      var $hiddenMsField = ms$('#' + COMMENT_ID);
      if (delivery) {
        var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
        $descriptionBlock.text(desc);  
        $hiddenMsField.val(desc);
        var itemsCost = 0;
        var items = mswidget.cartWidget.order.data['order_items'];
        for (var i = 0; i < items.length; i++) {
          itemsCost += items[i]['orderitem_cost'];
        }
        var $deliveryCost = ms$('#' + MS_RADIO_ID).closest('tr').find('span.num');
        $deliveryCost.text(delivery.cost_with_rules);
        mswidget.cartWidget.close();
      } else {
        $descriptionBlock.text('');
        $hiddenMsField.val('');
      }
    },
//необходимые для создания заказа поля
//возможно указывать и другие поля, см. объект Order в MultiShip SDK
    'order': {
      'recipient_comment': function () {
        return ms$('#' + COMMENT_ID).val() + " | " + ms$('#' + ADDRESS_ID).val();
        ;
      },
//выбранный метод оплаты
      'order_payment_method': function () {
        var CASH = 1,
          PREPAID = 3;
        //временно
        return CASH;
      },
    },
    'errorsEl': 'ms_errors',
//запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
//либо если createOrderFlag вернул false
    'runOrderCreation': function () { ms$('button:submit').click() },
//создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
    'createOrderFlag': function () {
      return ms$('#' + MS_RADIO_ID).is(':checked');
    },
//снятие выбора с варианта доставки Multiship (настроенного в CMS)
    'unSelectMsVariant': function () {
      ms$('#' + MS_RADIO_ID).prop('checked', false)
    },
//выбор варианта доставки Multiship (настроенного в CMS)
    'selectMsVariant': function () {
      ms$('#' + MS_RADIO_ID).prop('checked', true)
    }
  })
});
</script>
<div id="mswidget" class="ms-widget-modal"></div>
{%ENDIF%}
```

* Шаблон **Корзина**

```html
<!-- MultiShip Widget Start -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2205&sid=1441&key=933065f689343a8c3f9bf50531fd39d1"></script>  
<script type="text/javascript">
mswidget.ready(function () {
  mswidget.initCartWidget({
    //габариты 1 единицы усредненного товара
    'length': 10,
    'width': 20,
    'height': 4,

    'onLoad': function () {  
      //добавляем копию кнопки "Оформить заказ"
      var $submitButton = ms$('button:submit[name="next_step"]');
      var $newSubmitButton = ms$('<input type="button" data-mswidget-createorder value="'+$submitButton.text()+'" class="'+$submitButton.attr('class')+'">');
      $submitButton.before($newSubmitButton);
      $submitButton.hide();
    },
//необходимые для создания заказа поля
//возможно указывать и другие поля, см. объект Order в MultiShip SDK
    'order': {
      'order_items': function () {
        var items = [];
        ms$('table.fnt11n tbody tr.order').each(function () {
          var $tr = ms$(this);
          var item = {};
          item.orderitem_name = $tr.find('div.info a').first().text().replace(/(\r\n|\n|\r)/gm,"");
          item.orderitem_quantity = parseInt($tr.find('input.number').val());
          item.orderitem_cost = parseFloat($tr.find('span.num').first().text().replace(/\D+/, ''));
          items.push(item);
        });
        return items;
      },
    },
    //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
    //либо если createOrderFlag вернул false
    'runOrderCreation': function () { ms$('button:submit[name="next_step"]').click() },
    //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
    'createOrderFlag': function () {
      return true;
    },
    'weight': function () { return 1;},
    'totalItemsQuantity': function () { 
      var qty = [];
      ms$('table.fnt11n tbody tr.order').each(function () {
        var $tr = ms$(this);
        qty += parseInt($tr.find('input.number').val());
      });
      return qty;
    },
    'validateDelivery': false,
  })
});
</script>
<!-- MultiShip Widget End -->
```

* Шаблон **Просмотр Заказа**

```html
<!-- MultiShip -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2205&sid=1441&key=933065f689343a8c3f9bf50531fd39d1"></script> 
<script type="text/javascript">
  mswidget.ready(function () {
    mswidget.initCartWidget({
      'onLoad': function () {
        mswidget.cartWidget.order.confirmOrder({'order_num': parseInt(ms$('.fnt12n:first').find('td:eq(1)').text())});
      }
    })
  });
</script>
<!-- -->
```