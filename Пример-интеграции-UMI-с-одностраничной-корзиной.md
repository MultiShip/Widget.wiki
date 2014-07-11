**cms**: UMI

### Изменения в админ. панели

1. Создать через администраторскую часть способ доставки "Доставка MultiShip".
  Интернет - магазин - Доставка

![](http://i.imgur.com/Nd10zRh.png)

2. В файл xsltTpls/imports/cart.xsl в раздел <!-- СТРАНИЦА CART --> добавить код:

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&amp;lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=6576&amp;sid=4634&amp;key=c046f4c6a2ef5b45539f2b5b577ea694"></script>
<script type="text/javascript" src="/js/cart.js"></script>
```

3. В файл xsltTpls/imports/cart.xsl в раздел <!-- ЗАКАЗ ОФОРМЛЕН --> добавить код:

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&amp;lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=6576&amp;sid=4634&amp;key=c046f4c6a2ef5b45539f2b5b577ea694"></script>
<script type="text/javascript" src="/js/success.js"></script>
```

4. Создать в папке /js файл cart.js и добавить в него код виджета:
```html
mswidget.ready(function(){

ms$('#delivery5').attr('data-mswidget-open','');
ms$('div:contains("MultiShip")').after('<div id="delivery_description" style="color: red; font-size: 12px;"></div>');

ms$('.button_order_check').hide();
ms$('.button_order_check').after('<div><input type="submit" class="button_order_check" value="Оформить заказ" data-mswidget-createorder></div>')
ms$('input[name="delivery-id"]').change(function() {ms$('input#payment1').prop('checked',true)})

function products(){

 var arrayDOM = ms$('table.cart-info tbody tr.tov_ev');
 var totalData = [];
 var beforeArray = [];
 var text;
 

 arrayDOM.each(function() {
beforeArray = [];
 var name = ms$(this).find('td.name p:eq(0)').text();
 var quantity = ms$(this).find('td.amount input').val();
 var price = ms$(this).find('td.price').text().split(" ")[0];
 if (ms$(this).find('td.ves').text().split(" ")[0]) 
 { var weight = ms$(this).find('td.ves').text().split(" ")[0];  }
else { var weight = 0; }
 beforeArray = 
 {'name': name, 'quantity': quantity, 'price': price, 'weight': weight};
 
 totalData.push(beforeArray);

 });
 

 return totalData;

}


function getTotal(){
var func = products();
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;

ms$.each(func,function(key,value){
	totalQuantity += parseInt(value.quantity);
	totalPrice += parseFloat(value.price)*value.quantity;
	totalWeight += parseFloat(value.weight)*value.quantity;
});

totalObject = {'quantity':totalQuantity, 'price':totalPrice, 'weight': totalWeight/1000}
return totalObject;

}





      mswidget.initCartWidget({

        //получить указанный пользователем город
        'getCity': function () {
          var city = ms$('input[name="data[new][city]"]').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

         //общее количество товаров в корзине
        'totalItemsQuantity': function () { return getTotal().quantity },

        //общий вес товаров в корзине
        'weight': function () { return getTotal().weight },

        //общая стоимость товаров в корзине
        'cost': function () { return getTotal().price },

   

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
		  
		  ms$('div.payment_div ').not('div.payment_div:contains("Наличными")').hide();
		  ms$('#payment1').closest('div.payment_div').show();
			  
            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
			
			ms$('#result_delivery_price').text(delivery.cost_with_rules);
			
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
			  ms$('div.payment_div ').not('div.payment_div:contains("Наличными")').show();
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery-id"]', function () {
            if (ms$(this).not('#delivery5')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });

          //добавляем в форму отсутствующие поля "Улица", "Дом", "Индекс"
          var $streetField = ms$('<div><input type="text" id="street" placeholder="улица"></div>');
          var $houseField = ms$('<div><input type="text" id="house" placeholder="дом"></div>');
          var $indexField = ms$('<div><input type="text" id="index" placeholder="индекс"></div>');
          ms$('#city').after($streetField, $houseField, $indexField);
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#delivery5').prop('checked', false) },

        //автодополнение
        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#delivery5').is(':checked') },
		

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms$('input[name$="[fname]"]').val()},
          'recipient_last_name': function () { return ms$('input[name$="[lname]"]').val()},
          'recipient_phone': function () { return ms$('input[name$="[phone]"]').val()},
		  'recipient_email': function () { return ms$('input[name$="[email]"]').val()},
          'deliverypoint_street': function () { return ms$('input[name$="[street]"]').val()},
          'deliverypoint_house': function () { return ms$('input[name$="[house]"]').val()},
          'deliverypoint_index': function () { return ms$('input[name$="[index]"]').val()},
		  'deliverypoint_flat':   function () { return ms$('input[name$="[flat]"]').val()},
		

          //выбранный метод оплаты
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('#payment3').is(':checked')) {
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
			
			var func = products();
		
		ms$.each(func,function(key,value){
            items.push({
              'orderitem_name': value.name,
              'orderitem_quantity': value.quantity,
              'orderitem_cost': value.price
            });
           });
            return items;
          }
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
     'runOrderCreation': function () { ms$('.button_order_check').trigger('click') }
      })
    })

```

5. Создать в папке /js файл success.js и добавить в него код успешного создания заказа:

```html
 mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформлени¤, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num':ms$('.hide').text().replace(/[^\d]/g, "")})
              .done(function (data) {
                if (data.status == 'ok') {
                  console.log('«аказ создан успешно. ', data)
                } else {
                  //при правильной интеграции, на этом этапе ошибки быть не должно, так как вс¤ валидаци¤
                  //происходит на этапе вызова createOrder, и здесь в cookie уже валидные данные
                  console.log('ѕри создании заказа были ошибки.', data)
                }
              });
        }
      })
    })
```