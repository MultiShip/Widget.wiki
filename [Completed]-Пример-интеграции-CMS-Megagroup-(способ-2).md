**cms**: CMS Megagroup

### Изменения в админ. панели
Перейти в раздел Данные сайта - Интернет магазин - Магазин - Доставка. Добавить способ доставки MultiShip

![](http://i.imgur.com/bOSDcQj.png)

Далее, необходимо перейти в раздел Настройки - Шаблоны и открыть шаблон shop.tpl (необходимо проверить что это именно нужный шаблон)

### 1. Ищем участок кода, который содержит переменную с товарами
![](http://i.imgur.com/1HooysO.png)
```php
{elseif $mode == 'cart'}
```

**вставляем код**

```html
{assign var=ms_shops value=$products|@json_encode}
{literal}
<script>
var ms_jsons = '{/literal}{$ms_shops}{literal}';
var ms_carts = JSON.parse(ms_jsons);

ms_object = [];

$(document).ready(function(){

function get_me_quantity(product_id){
    return $("input[name='amounts["+product_id+"]']").val();
}

$.each(ms_carts, function(key, value){
    var product_id = value.kind_id;
    var ms_prod = [];
    var name = 'Товар не определен';
    var cost = 0;
    var quantity = 1;
    quantity = parseInt(get_me_quantity(product_id));
    name = value.name;
    cost = parseInt(value.price);
    ms_prod = {'cost':cost, 'name':name, 'quantity':quantity};
    ms_object.push(ms_prod);
})
localStorage.setItem('ms', JSON.stringify(ms_object));
})
</script>
{/literal}
```

### 2. Далее, задействуем участок кода с формой способов доставки
![](http://i.imgur.com/MNHf4i7.png)
```php
{elseif $mode == 'order'}
        {if $step == 'delivery'}
```

**добавляем код**

```html
 <div class="shop-cart-button" style="margin-top: 42px;">
            <a style="cursor:pointer;" id="ms_button" class="shop-cart-order" data-mswidget-createorder>Оформить заказ »</a>
        </div>

{assign var=ms_products value=$cart|@json_encode}
{assign var=ms_var value=$products|@json_encode}
{literal}
<script>

var ms_json = '{/literal}{$ms_products}{literal}';
var ms_cart = JSON.parse(ms_json);

var ms_var = '{/literal}{$ms_var}{literal}';
var ms_ship = JSON.parse(ms_var);
</script>
{/literal} 

<div id="mswidget" class="ms-widget-modal"></div>
   
{literal}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=2953&sid=1975&key=6fa1180a946ffd99cc6f219663c6b5ac"></script> 
        <script type="text/javascript">

$(document).ready(function(){
$('.shop-cart-order').not('#ms_button').hide();
});

    mswidget.ready(function(){

ms$('#delivery-detail-449606').append("<div><input type='button' data-mswidget-open value='Выбрать способ доставки'></div>");
ms$("#delivery-detail-449606 span:contains('Адрес доставки')").after("<div style='margin-top: 10px; margin-bottom: 10px'><input type='text' id='city' placeholder='Город'></div>");
ms$("#delivery-detail-449606").append("<div style='margin-top: 10px; color: red;' id='delivery_description'></div>");

function getTotalParams(){
        var totalQuantity = 0;
        var cost = weight = 0;
        var totalObj = {};
        ms$.each(ms_cart.cart, function(key, value){
            totalQuantity += value.amount;
            cost += parseFloat(value.sum);
            weight += parseFloat(value.weight);
        })
        totalObj = {'cost':cost, 'weight':weight, 'totalQuantity': totalQuantity};

        return totalObj;
    }
      mswidget.initCartWidget({
        //получить указанный пользователем город
        'getCity': function () {
          var city = ms$('#city').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        'el': 'mswidget',

        'totalItemsQuantity': function () { return getTotalParams().totalQuantity; },

        'weight': function () { return getTotalParams().weight; },

        'cost': function () { return getTotalParams().cost; },

        'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

        'onDeliveryChange': function (delivery) {
     
          if (delivery) {
            ms$('#delivery_description').text('Выбрана доставка '+mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            localStorage.setItem('ms_delivery', 'Выбрана доставка '+mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            localStorage.setItem('cost_with_rules', delivery.cost_with_rules);
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
          }
        },

        'onLoad': function () {
  
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('#delivery-449606')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });
        },

        'unSelectMsVariant': function () { ms$('#delivery-449606').prop('checked', false) },

        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

        'createOrderFlag': function () { return ms$('#delivery-449606').is(':checked') },

        'order': {
         
          'recipient_phone': function () { return ms$('#delivery-detail-449606 #delivery-phone').val() },
          'recipient_comment': function () { return ms$('#delivery-detail-449606 #delivery-address').val() },
         
          'order_items': function () {
          var ms_p = JSON.parse(localStorage.ms);
          var items = [];
          ms$.each(ms_p, function(key, value){
            items.push({
            'orderitem_name': value.name,
            'orderitem_quantity': value.quantity,
            'orderitem_cost': value.cost
          });
         })       
          return items;
        }
        },

        'errorsEl': 'ms_errors',

        'runOrderCreation': function () { document.getElementById('delivery-form').submit(); }
      })
    })
  </script>
{/literal}
```

### 3. Далее, задействуем участок кода с формой данных покупателя
![](http://i.imgur.com/vFOkRin.png)

```php
{elseif $step == 'order'}
```

**добавляем код**

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2953&sid=1975&key=6fa1180a946ffd99cc6f219663c6b5ac"></script> 
<script>
$(document).ready(function(){
$('#user_note').val(localStorage.ms_delivery);
$('.shop-cart-order').not('#ms_button').hide();
$('#user_note').hide();
$("label[for=user_note]").hide();
});
</script>
        <script type="text/javascript">
     mswidget.ready(function(){

    function getNameSurname(){
    var ns_obj = {};
    
    var all_cut = ms$('#user_fio').val().split(' ');
    ns_obj = {'name': all_cut[1], 'surname': all_cut[0]};
    return ns_obj;    
}

      mswidget.initCartWidget({
        'createOrderFlag': function () { return true; },
        'order': {
          'recipient_last_name': function () { return getNameSurname().surname; },
          'recipient_first_name': function () { return getNameSurname().name; },
          'recipient_phone': function () { return ms$('#user_phone').val(); },
          'recipient_email': function () { return ms$('#user_email').val(); },          
        },
        'errorsEl': 'ms_errors',
        'validateDelivery': false,
        'runOrderCreation': function () { document.getElementById('order-form').submit(); }
      })
    })
</script>

{/literal}


<div class="shop-cart-button" style="margin-top: 42px;">
            <a style="cursor:pointer;" id="ms_button" class="shop-cart-order" data-mswidget-createorder>Оформить заказ »</a>
        </div>
```

### 4. Завершающая страница, успешный заказ
![](http://i.imgur.com/v9zE2vY.png)

```php
 {elseif $step == 'payment'} //на сайте отсутствовали способы оплаты (0_o)
```

**добавляем код**

```html
{assign var=ms_numb value=$order|@json_encode}

{literal}

<script>
var ms_number = '{/literal}{$ms_numb}{literal}';
var ms_number = JSON.parse(ms_number);
</script>

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="https://multiship.ru/widget/loader?resource_id=2953&sid=1975&key=6fa1180a946ffd99cc6f219663c6b5ac"></script> 

<script type="text/javascript">
$(document).ready(function(){
    $(".shop2-order-completed div:contains('Доставка') strong").text(localStorage.cost_with_rules + ' руб.');
    var final_del = parseInt(localStorage.cost_with_rules);
    var final_cost = parseInt(ms_number.total);

    var super_final = (final_del) + (final_cost);

    $(".shop2-order-completed div:contains('Сумма к оплате') strong").text(super_final + ' руб.');

});

    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num': ms_number.order_id})
              .done(function (data) {
                if (data.status == 'ok') {
                  console.log('Заказ создан успешно. ', data);
                  localStorage.ms = '';
                } else {
                  //при правильной интеграции, на этом этапе ошибки быть не должно, так как вся валидация
                  //происходит на этапе вызова createOrder, и здесь в cookie уже валидные данные
                  console.log('При создании заказа были ошибки.', data)
                }
              });
        }
      })
    })
  </script>

{/literal}
```
