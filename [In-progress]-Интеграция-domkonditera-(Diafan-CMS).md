**cms**: Diafan CMS

### Изменения в админ. панели

в админ. панели добавлен вариант доставки MultiShip

![](http://i.imgur.com/GOItsKa.png)

в админ панели добавлено скрытое поле для данных доставки MultiShip

![](http://i.imgur.com/E5Khfhj.png)

### Изменения в коде

В файле **/themes/site.php**
Добавлен код виджета перед закрывающим тегом body
```html
<!-- Multiship Widget -->
  <script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>  
<script type="text/javascript">
  if (window.location.pathname == '/shop/basket/') {
    mswidget.ready(function () {
      var MS_DELIVERY_ID = 16;
      var MS_DESC_ID = 'ms_desc';
      var MS_RADIO_SELECTOR = '[name="delivery_id"][value="' + MS_DELIVERY_ID + '"]';
      mswidget.initCartWidget({
        //получить указанный пользователем город
        'getCity': function () {
          var city = ms$('.order_form_param4').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

//        //габариты 1 единицы усредненного товара
        'length': 10,
        'width': 10,
        'height': 10,

        //общее количество товаров в корзине
        'totalItemsQuantity': function () {
          return parseInt(ms$('td.cart_count').last().text());
        },

        //общий вес товаров в корзине
        'weight': function () {
          return 1
        },

        //общая стоимость товаров в корзине
        'cost': function () {
          return parseInt(ms$('td.cart_count').last().closest('tr').find('td.cart_summ').text().replace(/\D/, ''));
        },

        'onLoad': function () {
          //если страница с номером только что созданного заказа, то создаем заказ в MS
          if (document.location.search.indexOf('ORDER_ID') !== -1) {
            console.log('order created: ', 235);
            mswidget.cartWidget.order.confirmOrder({'order_num': 2365});
          }

          //добавляем копию кнопки "Оформить заказ"
          var $submitButton = ms$('.button_wrap').last().find('input:submit');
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
        },

        'onDeliveryChange': function (delivery) {
          var $descriptionBlock = ms$('#' + MS_DESC_ID);
          var $hiddenMsField = ms$('.order_form_param13').find('input');
          if (delivery) {
            var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
            $descriptionBlock.text(desc);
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
        }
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
foreach ($result['rows'] as $item)
{
  $itemId = explode('_', $item['id']);
  $itemId = $itemId[0];
  $props = DB::query("SELECT dspe.value1, dsp.name1, dsp.id
   FROM dk_shop_param_element dspe
    LEFT JOIN dk_shop_param dsp ON dsp.id = dspe.param_id
     WHERE dspe.element_id=%d", $itemId);
  $propsToDom = array();
  while($row = DB::fetch_array($props))
  {
    $row['count'] = $item['count'];
    $propsToDom[] = $row;
  }
  echo '<div style="display:none;" data-ms-measures="">'.json_encode($propsToDom).'</div>';
}
//
```

```php
//Block for MultiShip widget errors
echo '<div id="ms_errors"></div>';
```