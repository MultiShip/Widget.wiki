**cms**: CMS Megagroup

### Изменения в админ. панели
Перейти в раздел Данные сайта - Интернет магазин - Магазин - Доставка. Добавить способ доставки MultiShip

![](http://i.imgur.com/bOSDcQj.png)

Далее, необходимо перейти в раздел Настройки - Шаблоны и открыть шаблон shop.tpl (необходимо проверить что это именно нужный шаблон)

1. Ищем участок кода, который содержит переменную с товарами

```php
{elseif $mode == 'cart'}
```

вставляем код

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

2. Далее, задействуем участок кода с формой способов доставки

```php
{elseif $mode == 'order'}
        {if $step == 'delivery'}
```

добавляем код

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


