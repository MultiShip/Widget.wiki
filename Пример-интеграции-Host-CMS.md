**cms**: Host CMS

### Изменения в админ. панели

1. Создать через администраторскую часть способ доставки "Доставка MultiShip".
Интернет магазины - "Название магазина" - Доставка - Типы доставки - Добавить

![](http://i.imgur.com/cwqwKGd.png)

2. В файл modules/shop/cart/controller/show.php добавить код формирования массива с информацией о продукте

```php
	// Prices
					$oShop_Item_Controller = new Shop_Item_Controller();
					if (Core::moduleIsActive('siteuser'))
					{
						$oSiteuser = Core_Entity::factory('Siteuser')->getCurrent();
						$oSiteuser && $oShop_Item_Controller->siteuser($oSiteuser);
					}
					$oShop_Item_Controller->count($oShop_Cart->quantity);
			$aPrices = $oShop_Item_Controller->getPrices($oShop_Cart->Shop_Item);
					$amount += $aPrices['price_discount'] * $oShop_Cart->quantity;

					$tax += $aPrices['tax'] * $oShop_Cart->quantity;

					$weight += $oShop_Cart->Shop_Item->weight * $oShop_Cart->quantity;
				}
				
				//MultiShip
				
				$multishipProducts[] = array(
				'price' => $aPrices['price_tax'], 
				'weight' => $oShop_Cart->Shop_Item->weight, 
				'quantity' => $oShop_Cart->quantity, 
				'name' => $oShop_Cart->Shop_Item->name, 
				'length' => $oShop_Cart->Shop_Item->length, 
				'width' => $oShop_Cart->Shop_Item->width,
				'height' => $oShop_Cart->Shop_Item->height); 
				//$fullWeight = $weight;
			}
			else
			{
				$oShop_Cart->delete();
			}
		}
				
		//MultiShip
		
		//if (!empty($fullWeight)) { $weightPack = json_encode($fullWeight); }
		$productsPack = json_encode($multishipProducts);
		//if (!empty($weightPack)) { printf("<script type='text/javascript'>var ms_weight = ".$weightPack." </script>"); }
		printf("<script type='text/javascript'>var ms_product = ".$productsPack." </script>");
		
```

3. Вставить код виджета, разбитый по шагам оформления с помощью фильтра на страницу templates/template1/template.htm

```html

<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=5950&sid=4118&key=f9155004990a832bcf2cbe512040e7c5"></script>
<script type="text/javascript">
//Фильтр
$(document).ready(function(){
	var currentStep = $('input[name=step]').val();
	if ($('h2:contains("Данные доставки")').text() == 'Данные доставки') {currentStep = 5}
	if(currentStep == 1){
		//смотреть в консоли вывод - первая часть виджета - товары
		//возможно, эту часть можно удалить, если данные о товарах получены с бэкэенда 
		console.log('step', currentStep);
	}
	
	if(currentStep == 2){
		//смотреть в консоли вывод - вторая часть виджета - форма пользователя
		console.log('step', currentStep);



 mswidget.ready(function(){

ms$('form input.button').hide();
ms$('form input.button').after('<input type="button" value="Далее →" class="button" data-mswidget-createorder>');


function getTotal(){
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;


ms$.each(ms_product,function(key,value){
	totalQuantity += value.quantity;
	totalPrice += parseFloat(value.price)*value.quantity;
	totalWeight += parseFloat(value.weight)*value.quantity;
});

totalObject = {'quantity':totalQuantity, 'price':totalPrice, 'weight': totalWeight/1000}

return totalObject;

}




	
	ms$('#shop_country_location_city_id').on('change', function()
{
var city = ms$('#shop_country_location_city_id option:selected').text();
localStorage.setItem('ms_city',  city ); 

})
	
	

	

      mswidget.initCartWidget({

        
        //id элемента-контейнера
        'el': 'mswidget',

	
       
        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#ms_delivery').prop('checked', false) },

      

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return true },
	'validateDelivery' : false,

	'totalItemsQuantity': function () { return getTotal().quantity },
	'weight': function () { return getTotal().weight; },


        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
           'recipient_first_name': function () { return ms$('input[name=name]').val() },
          'recipient_last_name': function () { return ms$('input[name=surname]').val() },
	  'recipient_middle_name': function () { return ms$('input[name=patronymic]').val() },
          'recipient_phone': function () { return ms$('input[name=phone]').val() },     
 	  'recipient_email': function () { return ms$('input[name=email]').val() },  
          'deliverypoint_index': function () { return ms$('input[name=postcode]').val() },
 'recipient_comment': function () { var comment = ms$('input[name="address"]').val() + ' : ' + ms$('textarea[name="description"]').val();
		return comment },  

         

       
         
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('form').submit() }
      })
    })



	}
	
	if(currentStep == 3){
		//смотреть в консоли вывод - третья часть виджета - выбор доставки
		console.log('step', currentStep);


	mswidget.ready(function(){


ms$('form input.button').hide();
ms$('form input.button').after('<input type="button" value="Далее →" class="button" data-mswidget-createorder>');

ms$('td:contains("Доставка MultiShip")').next().html("<div id=\"delivery_description\" style=\"color: red;\"></div>");


	ms$("input:radio[value='2']").attr('data-mswidget-open', '');

function getTotal(){
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;


ms$.each(ms_product,function(key,value){
	totalQuantity += value.quantity;
	totalPrice += parseFloat(value.price)*value.quantity;
	totalWeight += parseFloat(value.weight)*value.quantity;
});

totalObject = {'quantity':totalQuantity, 'price':totalPrice, 'weight': totalWeight/1000}

return totalObject;

}

var cost = parseFloat(ms$('tr:contains("Доставка MultiShip") .total').text().replace(' ',''));


      mswidget.initCartWidget({

	//получить указанный пользователем город
        'getCity': function () {
          var city = localStorage.ms_city;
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
     

  /*габариты и количество по каждому товару в корзине
      'itemsDimensions': function () {
		var newArray = [];
		var params = 0;
		ms$.each(ms_product,function(key,value){
		    params = [parseFloat(value.height), parseFloat(value.length), parseFloat(value.width),
			parseInt(value.quantity)];
		 newArray.push(params);
		
		});
		console.log(newArray);
		return newArray;
		
		},*/

       
        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#ms_delivery').prop('checked', false) },

      

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('input:radio[value="2"]').is(':checked') },
     

        //обработка смены варианта доставки
        'onDeliveryChange': function (delivery) {
          //если выбран вариант доставки, выводим его описание и закрываем виджет, иначе произошел сброс варианта,
          //очищаем описание
          if (delivery) {


//Определение стоимости товаров + доставки
	function getCost(){
		var fullCost;
		
		fullCost = cost + delivery.cost_with_rules;
		localStorage.setItem('ms_full_cost', JSON.stringify( fullCost )); 
		ms$('tr:contains("Доставка MultiShip") .total').text(+ fullCost + ' руб.');
		
		return fullCost;
		}

		 getCost();
		
	localStorage.setItem('ms_cost', delivery.cost_with_rules); 

            ms$('#delivery_description').text(mswidget.cartWidget.view.helper.getDeliveryDescription(delivery));

localStorage.setItem('delivery_desc',   ms$('#delivery_description').text() );

            mswidget.cartWidget.close();

	ms$('td:contains("Доставка MultiShip")').next().next().html(+ delivery.cost_with_rules + ' руб.');

          } else {
            ms$('#delivery_description').text('')
          }
        },

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('input:radio[value="2"]')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          });

        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('input:radio[value="2"]').prop('checked', false) },

      

      


        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {

 'order_items': function() {
            var items = [];
		ms$.each(ms_product,function(key,val){

            items.push({
              'orderitem_name': val.name,
              'orderitem_quantity': val.quantity,
              'orderitem_cost': val.price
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
        'runOrderCreation': function () { ms$('form').submit() }
      })
    })

}

	
if(currentStep == 4){
		//Информация об оплате
		
		console.log('step', currentStep);

 mswidget.ready(function(){

function getTotal(){
var totalObject = {};
var totalQuantity = totalWeight = totalPrice= 0;


ms$.each(ms_product,function(key,value){
	totalQuantity += value.quantity;
	totalPrice += parseFloat(value.price)*value.quantity;
	totalWeight += parseFloat(value.weight)*value.quantity;
});

totalObject = {'quantity':totalQuantity, 'price':totalPrice, 'weight': totalWeight/1000}

return totalObject;

}

ms$('form input.button').hide();
ms$('form input.button').after('<input type="button" value="Далее →" class="button" data-mswidget-createorder>');

      mswidget.initCartWidget({

  //общее количество товаров в корзине
        'totalItemsQuantity': function () { return getTotal().quantity },

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag' : function () { return true},
	'validateDelivery' : false,


        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
         

          //выбранный метод оплаты
          'order_payment_method': function () {
            var CASH = 1,
                PREPAID = 3;
            var orderPaymentMethod;
            if (ms$('input:radio[value="1"]').is(':checked')) {
              orderPaymentMethod = CASH;
            } else {
              orderPaymentMethod = PREPAID;
            }
            return orderPaymentMethod
          }
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('form').submit() }
      })
    })


	}

if(currentStep == 5){
		//Успешное создание заказа

    mswidget.ready(function(){
var description = localStorage.delivery_desc;
var fullCost =  localStorage.ms_full_cost;
var cost = localStorage.ms_cost;
	
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
         mswidget.cartWidget.order.confirmOrder({'order_num': <?= $_SESSION['last_order_id']?> })
              .done(function (data) {
                if (data.status == 'ok') {
		
		ms$('td:contains("Доставка")').text('Доставка Multiship: ' + description);
		ms$('tr:contains("Доставка") td:eq(3)').text(cost + ' руб.');
		ms$('tr:contains("Доставка") td:eq(4)').text(cost + ' руб.');
		ms$('td:contains("Итого")').next().text(fullCost + ' руб.');


                  console.log('Заказ создан успешно. ', data)
                } else {
                  //при правильной интеграции, на этом этапе ошибки быть не должно, так как вся валидация
                  //происходит на этапе вызова createOrder, и здесь в cookie уже валидные данные
                  console.log('При создании заказа были ошибки.', data)
                }
              });
        }
      })
    })


		console.log('step', currentStep);
	}


})


</script>
	
<div id="mswidget" class="ms-widget-modal"></div>  
```
