## **cms**: Joomla 2.5.1 + VirtueMart 2.6.6

### 1. Создание в админ панели способа доставки "Доставка MultiShip"
![](http://i.imgur.com/GM7bh1q.png)
![](http://i.imgur.com/NmD6XfO.png)

### 2. Произведение редактирования шаблона корзины VirtueMart
**/components/com_virtuemart/views/cart/tmpl/default.php**

**а)**_Собираем нужную информацию_
```php
{php}
$button='<input type="button" class="vm-button-correct" data-mswidget-createorder value="Confirm Order">'; // кнопка для подмены
$cart_info=array();
$i=0;
foreach ($this->cart->products as $line) //сбор нужных данных о товарах из корзины
{
	$cart_info[$i]['name']=$line->product_name;
	$cart_info[$i]['cost']=(int)$line->product_price;
	$cart_info[$i]['quantity']=(int)$line->quantity;
	$cart_info[$i]['weight']=(float)$line->product_weight;
	if ($line->product_lwh_uom=='M')
	{
		$cart_info[$i]['dim']['length']=(float)$line->product_length*100;
		$cart_info[$i]['dim']['width']=(float)$line->product_width*100;
		$cart_info[$i]['dim']['height']=(float)$line->product_height*100;
	}
	else
	{
		$cart_info[$i]['dim']['length']=(float)$line->product_length;
		$cart_info[$i]['dim']['width']=(float)$line->product_width;
		$cart_info[$i]['dim']['height']=(float)$line->product_height;
	}	
	$i++;
}
$client_info=array(); //сбор необходимых данных клиента
$client_info['first_name']=$this->cart->BT['first_name'];
$client_info['last_name']=$this->cart->BT['last_name'];
$client_info['city']=$this->cart->BT['city'];
$client_info['address']=$this->cart->BT['address_1'];
$client_info['zipcode']=$this->cart->BT['zip'];
$client_info['phone']=$this->cart->BT['phone_1'];

$products_in_cart=json_encode($cart_info);
$client_info=json_encode($client_info);
{/php}
```

**б)**_Внедряем виджет_
```html
{html}
<div id="mswidget" class="ms-widget-modal"></div>
<div id="ms_errors"></div>
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=8612&sid=6262&key=136b132ce3d64b942be5d3846b1f8522"></script> 
  <script type="text/javascript">
  	var cart=<?=$products_in_cart ?>;
  	var client=<?=$client_info ?>;
  	var cart_values={
  		'quantity':0,
  		'weight':0,
  		'cost':0
 	 };
    mswidget.ready(function(){
    ms$('input#shipment_id_2').attr('data-mswidget-open','');
	ms$.each(cart, 
		function()
		{
			 cart_values['quantity']+=this.quantity;
			 cart_values['weight']+=this.weight*this.quantity;
			 cart_values['cost']+=parseInt(this.cost)*this.quantity;
		}
		);


      mswidget.initCartWidget({
        //получить указанный пользователем город
        'getCity': function () {
           var city = ms$('.vm2-city').val();
          if (city) {
            return {value: city};
          } else {
            return false;
          }
        },

        //id элемента-контейнера
        'el': 'mswidget',

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return cart_values.quantity },

        //общий вес товаров в корзине
        'weight': function () { return cart_values.weight }, 

        //общая стоимость товаров в корзине
        'cost': function () { return cart_values.cost },

        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {
            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));
            mswidget.cartWidget.close();
          } else {
            ms$('#delivery_description').text('')
          }
        },

        'onLoad': function () {
          ms$(document).on('click', 'input:radio[name="virtuemart_shipmentmethod_id"]', function () {
            if (ms$(this).not('#shipment_id_2')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });},

                //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#shipment_id_2').prop('checked', false) },

        //автодополнение
        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

        'errorsEl': 'ms_errors',

        'createOrderFlag': function () { return ms$('#shipment_id_2').is(':checked') },
        'runOrderCreation': function () { ms$('#checkoutForm').submit() },
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return client.first_name },
          'recipient_last_name': function () { return client.last_name },
          'recipient_phone': function () { return client.phone },
          'recipient_phone': function () { return client.phone },
          //'deliverypoint_street': function () { return client.first_name },
          //'deliverypoint_house': function () { return client.first_name },
          'recipient_comment': function() {return client.address},
          'deliverypoint_index': function () { return client.zipcode },
          'order_items': function () {
            var items = [];
            	ms$.each(cart, 
					function()
					{
						items.push(
							{
							'orderitem_name': this.name,
							'orderitem_quantity': this.quantity,
							'orderitem_cost': parseInt(this.cost)
							});
					});
            return items;
        	},
          //выбранный метод оплаты
          'order_payment_method': function () 
	          {
	            var CASH = 1,
	                PREPAID = 3;
	            var orderPaymentMethod;
	            if (ms$('#payment_cash').is(':checked')) {
	              orderPaymentMethod = CASH;
	            } else {
	              orderPaymentMethod = PREPAID;
	            }
	            return orderPaymentMethod
	          },
          
			},	
        
       });
})
  </script>
{/html}
```

**в)** Производим замену кнопки заготовленной ранее в пункте **а)**
```php
{php}
echo $button; // вместо $this->checkout_link_html
{/php}
```

### 3. Редактирование шаблона успешного создания заказа
**/components/com_virtuemart/views/cart/tmpl/order_done.php**
```html
{html}
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
 <script src="https://multiship.ru/widget/loader?resource_id=8612&sid=6262&key=136b132ce3d64b942be5d3846b1f8522"></script> 
<script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        \'onLoad\': function () {
          mswidget.cartWidget.order.confirmOrder({\'order_num\': ms$(".vmorder-done-nr").next().text()})
              .done(function (data) {
                if (data.status == \'ok\') {
                  сonsole.log(\'Заказ создан успешно. \', data)
                } else {
                  console.log(\'При создании заказа были ошибки.\', data)
                }
              });
        }
      })
    })
  </script>
{/html}
```
