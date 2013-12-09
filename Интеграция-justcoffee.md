**cms**: 1C-Битрикс

### Изменения в админ. панели

в админ. панели добавлен вариант доставки MultiShip:
![](http://i.imgur.com/6pgOeOm.png)

в админ. панели добавлено 2 свойства заказа:
![](http://i.imgur.com/ppKy9SZ.png)

в админ. панели добавлена группа для свойств заказа:
![](http://i.imgur.com/AAg5Sny.png)

### Изменения в коде

Создана копия шаблона компонента sale.order.ajax **template_ms**

`/bitrix/templates/two_column/components/bitrix/sale.order.ajax/template_ms`  
  
  

В файле **/bitrix/templates/two_column/components/bitrix/sale.order.ajax/template_ms/template.php**

Добавлен код:

```html
<!-- MultiShip Widget Start -->
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=125&sid=278&key=c9a08b56989cf8b17cb45d9dc7f8fd86"></script>  
<script type="text/javascript">
mswidget.ready(function () {
  var HIDDEN_DESCRIPTION_ID = 'ORDER_PROP_24';
  var HIDDEN_DELIVERY_COST_ID = 'ORDER_PROP_25';
  var MS_RADIO_ID = 'ID_DELIVERY_ID_5';
  var ADDRESS_ID = 'ORDER_PROP_7';
  var NAME_ID = 'ORDER_PROP_1';
  var EMAIL_ID = 'ORDER_PROP_2';
  var PHONE_ID = 'ORDER_PROP_3';
  var COMMENT_NAME = 'ORDER_DESCRIPTION';
  mswidget.initCartWidget({
    //получить указанный пользователем город
    'getCity': function () {
      var city = ms$('#ORDER_PROP_6_val').val();
      if (city) {
        return {value: city};
      } else {
        return false;
      }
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
      ms$('table.equipment tbody tr').each(function () {
        totalQty += parseInt(ms$(this).find('td').eq(4).text())
      });
      return totalQty;
    },

//общий вес товаров в корзине
    'weight': function () {
      var weight = parseFloat(ms$('td:contains("Общий вес:")').next('td').text())
      return weight;
    },

//общая стоимость товаров в корзине
    'cost': function () {
      var cost = parseFloat(ms$('td:contains("Товаров на:")').next('td').text())
      return cost;
    },

    'onLoad': function () {
      //если страница с номером только что созданного заказа, то создаем заказ в MS
      if (document.location.search.indexOf('ORDER_ID') !== -1) {
        var $formDiv = ms$('#order_form_div');
        var orderNum = $formDiv.find('b').first().text().replace('№', '');
        console.log('order created: ', orderNum);
        mswidget.cartWidget.order.confirmOrder({'order_num': orderNum});
      }
//добавляем копию кнопки "Оформить заказ"
      var $submitButton = ms$('.bt3.order_ajax_submit');
      var $newSubmitButton = $submitButton.clone();
      $newSubmitButton.
        attr('name', '').attr('onclick', '').removeClass('order_ajax_submit').
        attr('data-mswidget-createorder', '');
      $submitButton.before($newSubmitButton);
      $submitButton.hide();

//модифицируем стандартный submitForm таким образом,
//что при клике на радиокнопку MS ничего не перезагружается
      if (window.submitForm) {
        window.nativeSubmitForm = window.submitForm;
        window.submitForm = function (val, e) {
			var el = e || window.event ? window.event.srcElement : null;
			if (el && el.id == MS_RADIO_ID) {
				return false;
			}
			nativeSubmitForm(val);
        };
      }

//при клике на вариант доставки MS открыть виджет
      ms$(document).on('click', '#' + MS_RADIO_ID, function (e) {
        mswidget.cartWidget.open();
      });

//при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
//в виджете
      ms$(document).on('click', '.order-info input:radio', function () {
        if (ms$(this).not('#' + MS_RADIO_ID)) {
          mswidget.cartWidget.setDeliveryVariant(null);
        }
      });

      ms$('#' + MS_RADIO_ID).prop('checked', false);
      ms$('#' + ADDRESS_ID).val('');
    },
    'onDeliveryChange': function (delivery) {
      var $descriptionBlock = ms$('#' + MS_RADIO_ID).
        closest('tr').find('[for="' + MS_RADIO_ID + '"]');
      var $hiddenMsField = ms$('#' + HIDDEN_DESCRIPTION_ID);
      var $hiddenDeliveryCostField = ms$('#' + HIDDEN_DELIVERY_COST_ID);
      window.MS_DELIVERY_DESC = window.MS_DELIVERY_DESC || $descriptionBlock.text();
      if (delivery) {
        var desc = mswidget.cartWidget.view.helper.getDeliveryDescription(delivery);
        $descriptionBlock.text(desc);
        $hiddenMsField.val(desc);
        $hiddenDeliveryCostField.val(delivery.cost_with_rules);
        if (delivery.pickuppoint) {
          ms$('#' + ADDRESS_ID).val(desc);
        }
        var itemsCost = parseFloat(ms$('td:contains("Товаров на:")').next('td').text().replace(' руб', '').replace(' ', ''));
        var $deliveryCost = ms$('td:contains("Доставка:")').next('td');
        var $totalCost = ms$('td:contains("Итого:")').next('td');
        var totalCost = delivery.cost_with_rules + itemsCost;
        $deliveryCost.text(delivery.cost_with_rules + ' руб');
        $totalCost.text(totalCost + ' руб');
        mswidget.cartWidget.close();
      } else if (window.MS_DELIVERY_DESC) {
        $descriptionBlock.text(window.MS_DELIVERY_DESC);
        $hiddenMsField.val('');
        $hiddenDeliveryCostField.val('');
      }
    },
//необходимые для создания заказа поля
//возможно указывать и другие поля, см. объект Order в MultiShip SDK
    'order': {
      'recipient_first_name': function () {
        return ms$('#' + NAME_ID).val();
      },
      'recipient_phone': function () {
        return ms$('#' + PHONE_ID).val();
      },
      'recipient_comment': function () {
        return ms$('[name="' + COMMENT_NAME + '"]').val() + " | " + ms$('#' + ADDRESS_ID).val();
        ;
      },
      'recipient_email': function () {
        return ms$('#' + EMAIL_ID).val();
      },
//выбранный метод оплаты
      'order_payment_method': function () {
        var CASH = 1,
          PREPAID = 3;
        var orderPaymentMethod;
        if (ms$('#ID_PAY_SYSTEM_ID_1').is(':checked')) {
          orderPaymentMethod = CASH;
        } else {
          orderPaymentMethod = PREPAID;
        }
        return orderPaymentMethod
      },

//товарные позиции в заказе (возможные )
//возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
      'order_items': function () {
        var items = [];
        ms$('table.equipment tbody tr').each(function () {
          var $tds = ms$(this).find('td');
          var item = {};
          item.orderitem_name = $tds.eq(0).text();
          item.orderitem_quantity = parseInt($tds.eq(4).text());
          item.orderitem_cost = parseFloat($tds.eq(5).text());
          items.push(item);
        });
        return items;
      }
    },
	'onValidationEnd': function (errorMessages) {
		ms$('#ms_errors').remove();
		if(errorMessages.length > 0) {
			var $errorsEl = ms$('<div id="ms_errors" class="errortext" style="font-weight: bold;font-size: 14px;color: red;text-shadow: 0px 1px 1px rgba(255, 255, 255, 0.4);border: 1px solid rgb(209, 209, 209);padding: 5px 0 5px 20px;background: linear-gradient(to bottom, rgb(247, 247, 247) 0%, rgb(198, 198, 198) 100%) repeat scroll 0% 0% transparent;margin:0 0 10px 0"></div>');
			var $ul = ms$('<ul></ul>');
			ms$.each(errorMessages, function(index, message){
				$ul.append('<li>'+message+'</li>');
			});
			$errorsEl.html($ul);
			ms$('#order_form_content').prepend($errorsEl);
			ms$(window).scrollTop($errorsEl.position().top - 20);
		}
    },
//запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
//либо если createOrderFlag вернул false
    'runOrderCreation': function () { submitForm('Y') },
//создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
    'createOrderFlag': function () {
      return ms$('#' + MS_RADIO_ID).is(':checked') || $('[name="DELIVERY_ID"]').length === 1;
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
<!-- MultiShip Widget End -->
```

Что делает: инициализация виджета, блоки-контейнеры для виджета и сообщений об ошибках

В файле **/bitrix/templates/two_column/components/bitrix/sale.order.ajax/template_ms/props.php**

Добавлен код:

```php
//Code Block For MultiShip Start
if('ms_hidden' == $arProperties["GROUP_NAME"]) {
  $isHidden = true;
} else {
  $isHidden = false;
}
//Code Block For MultiShip End
```

Изменена **строка 24**
```php
<?echo $isHidden ? '' : $arProperties["NAME"]; //Line Is Changed By MultiShip
```

Изменены **строки 41 42**
```html
<input <?if($isHidden) echo 'style="display: none;"'?> type="text" maxlength="250" class="input_text_style" size="<?=$arProperties["SIZE1"]?>" value="<?=$arProperties["VALUE"]?>" name="<?=$arProperties["FIELD_NAME"]?>" id="<?=$arProperties["FIELD_NAME"]?>">
<?php if(!$isHidden): ?><br><?php endif; //Line Is Changed By MultiShip?>
```

Что делает: скрывает свойства заказа в форме оформления заказа, те, что добавлены в группу свойств ms_hidden

В файле **/bitrix/php_interface/init.php** 

Добавлен код:

```php
 //MultiShip start
AddEventHandler("sale", "OnBeforeOrderAdd", "SetMultiShipDeliveryCost");
function SetMultiShipDeliveryCost(&$arFields) 
{
    if ($arFields['DELIVERY_ID'] == 5 && isset($_POST['ORDER_PROP_25'])) {
        $arFields['PRICE_DELIVERY'] = $_POST['ORDER_PROP_25'];
    }
    file_put_contents(dirname(__FILE__).'/log2.txt',  print_r(array('OnBeforeOrderAdd',$arFields, $_POST), true), FILE_APPEND);
    return $arFields;
}
//MultiShip end
```

Что делает: записывает стоимость доставки MultiShip в поле "Стоимость доставки" заказа

В файле **/bitrix/templates/two_column/components/bitrix/sale.order.ajax/template_ms/delivery.php**

изменена **строка 80**

```html
<input type="radio" id="ID_DELIVERY_ID_<?= $arDelivery["ID"] ?>" name="<?=$arDelivery["FIELD_NAME"]?>" value="<?= $arDelivery["ID"] ?>"<?if ($arDelivery["CHECKED"]=="Y" && $arDelivery["ID"] != 5) echo " checked";?> onclick="submitForm('', this);">
```

Что делает: передает элемент в submitForm, снимает выбор по умолчанию с варианта доставки MultiShip