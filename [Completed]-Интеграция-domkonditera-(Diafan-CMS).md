**cms**: Diafan CMS

### Изменения в админ. панели

в админ. панели добавлен вариант доставки MultiShip

![](http://i.imgur.com/GOItsKa.png)

в админ панели добавлено скрытое поле для данных доставки MultiShip

![](http://i.imgur.com/E5Khfhj.png)

### Изменения в коде

В файле **/themes/site-cart.php**
Добавлен код виджета перед закрывающим тегом body
```html
<!-- Multiship Widget -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script type="text/javascript" src="https://multiship.ru/widget/loader?resource_id=2155&sid=1411&key=815d2e5be9941618f26282a120871678"></script>
<script type="text/javascript">
if (window.location.pathname == '/shop/basket/') {
  mswidget.ready(function () {
    var MS_DELIVERY_ID = 16;
    var MS_DESC_ID = 'ms_desc';
    var MS_RADIO_SELECTOR = '[name="delivery_id"][value="' + MS_DELIVERY_ID + '"]';
    var COD_PAYMENT_ID = 1;
    var WEIGHT_PROP_ID = 7;
    var WIDTH_PROP_ID = 8;
    var LENGTH_PROP_ID = 9;
    var HEIGHT_PROP_ID = 10;

    /**
     * получение значения свойства товара по ID свойства из массива свойствя
     * @param props
     * @param propId
     * @returns String
     */
    var getPropValueByPropId = function (props, propId) {
      var value = null;
      ms$.each(props, function (index, prop) {
        if (prop.id == propId) {
          value = prop.value1;
          return false;
        }
      });
      return value;
    };


    mswidget.initCartWidget({
      //получить указанный пользователем город
      'getCity': function () {
        var city = ms$('.order_form_param4 input').val();
        if (city) {
          return {value: city};
        } else {
          return false;
        }
      },

      'setCity': function (city, region) {
        ms$('.order_form_param4').find('input').val(city + ', ' + region);
      },

      //id элемента-контейнера
      'el': 'mswidget',

//        //габариты 1 единицы усредненного товара
      'length': 10,
      'width': 10,
      'height': 10,

      //общее количество товаров в корзине
      'totalItemsQuantity': function () {
        return 1; //parseInt(ms$('td.cart_count').last().text());
      },

      //общий вес товаров в корзине
      'weight': function () {
        var totalWeight = 0;

        if (window.msResult && msResult.rows) {
          ms$.each(msResult.rows, function (index, item) {
            var count = parseInt(ms$('.cart_count input').eq(index).val());
            totalWeight += parseFloat(getPropValueByPropId(item.props, 7).replace(',', '.')) * count;
          });
        }
        return totalWeight || 1;
      },

      //общая стоимость товаров в корзине
      'cost': function () {
        return parseInt(ms$('td.cart_count').last().closest('tr').find('td.cart_summ').text().replace(/\D/, ''));
      },

      'onLoad': function () {
        //если страница с номером только что созданного заказа, то создаем заказ в MS
        if (ms$('#multiship_order_num').length > 0) {
          var orderNum = ms$('#multiship_order_num').text();
          mswidget.cartWidget.order.confirmOrder({'order_num': orderNum});
        }

        //добавляем копию кнопки "Оформить заказ"
        var $submitButton = ms$('.cart_form.ajax .button_wrap').last().find('input:submit');
        var $newSubmitButton = $submitButton.clone();
        $newSubmitButton.
          attr('type', 'button').attr('data-mswidget-createorder', '');
        $submitButton.before($newSubmitButton);
        $submitButton.hide();

        //при клике на вариант доставки MS открыть виджет
        ms$(document).on('click', MS_RADIO_SELECTOR, function (e) {
          mswidget.cartWidget.open();
        });

        //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
        //в виджете
        ms$(document).on('click', '[name="delivery_id"]', function () {
          if (ms$(this).not(MS_RADIO_SELECTOR)) {
            mswidget.cartWidget.setDeliveryVariant(null);
          }
        });

        ms$(MS_RADIO_SELECTOR).prop('checked', false);
        ms$(MS_RADIO_SELECTOR).closest('tr').find('.cart_delivery_name').append('<span id="ms_desc"></span>');
        ms$('.order_form_param13').hide();
        ms$(document).on('click', '.cart_recalc input', function () {
          mswidget.cartWidget.setDeliveryVariant(null);
        });
        var interval = setInterval(function () {
          if (!mswidget.cartWidget.msDeliverySelected()) {
            ms$(MS_RADIO_SELECTOR).prop('checked', false)
          }
        }, 500);

        //при клике на пересчитать, перезагрузить виджет
        ms$(document).on('click', '.cart_recalc input:submit', function () {
          mswidget.city = {};
        })
      },

      'onDeliveryChange': function (delivery) {
        var $descriptionBlock = ms$('#' + MS_DESC_ID);
        var $hiddenMsField = ms$('.order_form_param13').find('input');
        if (delivery) {
          var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
          $descriptionBlock.text(' (' + desc + ')');
          $hiddenMsField.val(desc + '; Стоимость: ' + delivery.cost_with_rules + ' р.');

          var itemsCost = parseInt(ms$('td.cart_count').last().closest('tr').find('td.cart_summ').text().replace(/\D/, ''));
          var $deliveryCost = ms$(MS_RADIO_SELECTOR).closest('tr').find('.cart_summ');
          var $totalCost = ms$('td.cart_summ').last();
          var totalCost = delivery.cost_with_rules + itemsCost;
          $deliveryCost.text(delivery.cost_with_rules);
          $totalCost.text(totalCost);
          mswidget.cartWidget.close();
        } else {
          $descriptionBlock.text('');
          $hiddenMsField.val('');
        }
      },

      //снятие выбора с варианта доставки Multiship (настроенного в CMS)
      'unSelectMsVariant': function () {
        ms$(MS_RADIO_SELECTOR).prop('checked', false)
      },

      //выбор варианта доставки Multiship (настроенного в CMS)
      'selectMsVariant': function () {
        ms$(MS_RADIO_SELECTOR).prop('checked', true)
      },

      //необходимые для создания заказа поля
      //возможно указывать и другие поля, см. объект Order в MultiShip SDK
      'order': {
        'recipient_first_name': function () {
          var splittedName = ms$('.order_form_param1').find('input').val() || '';
          if (splittedName) {
            splittedName = splittedName.split(' ');
          }
          return splittedName[1] || splittedName[0];
        },
        'recipient_last_name': function () {
          var splittedName = ms$('.order_form_param1').find('input').val() || '';
          if (splittedName) {
            splittedName = splittedName.split(' ');
          }
          return splittedName[0];
        },
        'recipient_phone': function () {
          return ms$('.order_form_param3').find('input').val();
        },
        'recipient_comment': function () {
          return ms$('.order_form_param9').find('textarea').val();
        },
        'recipient_email': function () {
          return ms$('.order_form_param2').find('input').val();
        },
        //выбранный метод оплаты
        'order_payment_method': function () {
          var CASH = 1,
            PREPAID = 3;
          var orderPaymentMethod;
          if (ms$('.cart_payment input[value="' + COD_PAYMENT_ID + '"]').is(':checked')) {
            orderPaymentMethod = CASH;
          } else {
            orderPaymentMethod = PREPAID;
          }
          return orderPaymentMethod
        },
        //товарные позиции в заказе (возможные )
        'order_items': function () {
          var items = [];
          ms$('table.cart tbody tr').each(function () {
            if (ms$(this).find('.cart_name').length > 0) {
              var $tr = ms$(this);
              var linkText = $tr.find('.cart_name a').eq(1).text();
              var articleIndex = linkText.indexOf('Артикул');
              var item = {};
              item.orderitem_name = linkText.substr(0, articleIndex);
              item.orderitem_article = linkText.substr(articleIndex).replace('Артикул: ', '');
              item.orderitem_quantity = $tr.find('.cart_count input').val();
              item.orderitem_cost = $tr.find('.cart_price').text().replace(/\D/, '');
              items.push(item);
            }
          });
          return items;
        },
        'deliverypoint_index': function () {
          return ms$('.order_form_param10').find('input').val();
        },
        'deliverypoint_street': function () {
          return ms$('.order_form_param5').find('input').val();
        },
        'deliverypoint_house': function () {
          return ms$('.order_form_param6').find('input').val();
        },
        'deliverypoint_build': function () {
          return ms$('.order_form_param7').find('input').val();
        },
        'deliverypoint_flat': function () {
          return ms$('.order_form_param8').find('input').val();
        }
      },
      'errorsEl': 'ms_errors',
      //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
      //либо если createOrderFlag вернул false
      'runOrderCreation': function () {
        ms$('.cart_form.ajax input:submit').click();
      },
      //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
      'createOrderFlag': function () {
        return ms$(MS_RADIO_SELECTOR).is(':checked');
      },
      'autocomplete': ['city'],
      'cityEl': '.order_form_param4 input'
    })
  });
}
</script>
<div id="mswidget" class="ms-widget-modal"></div>
<!-- -->
```

В файле **/modules/cart/views/cart.view.form.php**

Добавлен код для отображения номера заказа после оформления

```php
  //For Multiship order num sync
  if (isset($_SESSION['order']))
  {
    $orderNum = end($_SESSION['order']);
    reset($_SESSION['order']);
    if (!isset($_SESSION['last_shown_num']) || $_SESSION['last_shown_num'] < $orderNum)
    {
      echo 'Заказ <span id="multiship_order_num">' . $orderNum . '</span> успешно создан.';
      $_SESSION['last_shown_num'] = $orderNum;
    }
  }
  //
```

Добавлен код для передачи габаритов на страницу оформления заказа

```php
//Dimensions for MultiShip widget
$msResult = $result;
foreach ($msResult['rows'] as $key => $item) {
	$itemId = explode('_', $item['id']);
	$itemId = $itemId[0];
	$props = DB::query("SELECT dspe.value1, dsp.name1, dsp.id
		FROM dk_shop_param_element dspe
		LEFT JOIN dk_shop_param dsp ON dsp.id = dspe.param_id
		WHERE dspe.element_id=%d", $itemId);
  $itemProps = array();
	while ($row = DB::fetch_array($props)) {
		$itemProps[] = $row;
	}
  $msResult['rows'][$key]['props'] = $itemProps;
}
$encodedResult = json_encode($msResult);
echo <<<HEREDOC
<script type="text/javascript">var msResult = $encodedResult;</script>
HEREDOC;
//
```

```php
//Block for MultiShip widget errors
echo '<div id="ms_errors"></div>';
```