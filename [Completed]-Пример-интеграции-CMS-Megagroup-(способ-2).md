**cms**: CMS Megagroup

### Изменения в админ. панели
Перейти в раздел Данные сайта - Интернет магазин - Магазин - Доставка. Добавить способ доставки MultiShip

![](http://i.imgur.com/bOSDcQj.png)

Далее, необходимо перейти в раздел Настройки - Шаблоны и открыть шаблон shop.tpl (необходимо проверить что это именно нужный шаблон)

1. Ищем участок кода, который содержит переменную с товарами

```php
{elseif $mode == 'cart'}
```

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
