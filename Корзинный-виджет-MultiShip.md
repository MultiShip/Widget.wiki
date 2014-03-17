## Содержание

### Внимание! Примеры интеграций [здесь](https://github.com/Multiship/widget/wiki) - это ОБРАЗЦЫ, а не 100% руководства.

* [Что это такое?](#what-is-it)
* [Пример интеграции виджета](#example)
    * [Шаг 1](#example-step1)
    * [Шаг 2](#example-step2)
    * [Шаг 3](#example-step3)
    * [Шаг 4](#example-step4)
* [Описание API](#widget-api)
    * [mswidget](#mswidget)
    * [CartWidget](#CartWidget)
        * [Параметры инициализации корзинного виджета](#CartWidget.parameters)
    * [MsOrder](#MsOrder)

<a name="wiki-what-is-it">
## Что это такое?

![](http://i.imgur.com/mrCaCSM.png)

Это javascript-модуль, который может быть встроен на любую страницу любого сайта, аналогично модулям Яндекс-Карты, Google Analytics и т.д. 

Основные функции виджета:

* возможность выбора варианта доставки из тех, что предоставляет MultiShip, в корзине интернет-магазина;
* сбор данных о заказе в процессе оформления заказа и автоматическое создание заказа в ЛК MultiShip после создания заказа в CMS интернет-магазина.

Данные функции могут быть реализованы совместно или по отдельности (если, например, создание заказа уже происходит с использованием backend-интеграции через openAPI MultiShip).

<a name="wiki-example">
## Пример интеграции виджета

Имеем условную корзину интернет-магазина:

>![](http://i.imgur.com/P5F4n8q.png)

HTML:
```html
<body>
<form action="/success.html">
  <fieldset style="float:left">
    <legend>Получатель</legend>
    <div><input type="text" name="name" placeholder="имя" id="name"></div>
    <div><input type="text" name="surname" placeholder="фамилия" id="surname"></div>
    <div><input type="text" name="city" placeholder="город" id="city"></div>
    <div><input type="text" name="house" placeholder="дом" id="house"></div>
    <div><input type="text" name="index" placeholder="индекс" id="index"></div>
  </fieldset>
  <div style="float:left">
    <fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
    </fieldset>
    <fieldset>
      <legend>Оплата</legend>
      <div><label><input type="radio" name="payment">Наличными при получении</label></div>
      <div><label><input type="radio" name="payment">Оплата Webmoney</label></div>
    </fieldset>
    <div><input type="submit" value="оформить заказ"></div>
  </div>
</form>
</body>
```

### Задача: 

встроить в эту корзину виджет MultiShip, чтобы:

1. Покупатель мог выбирать вариант доставки из предлагаемых MultiShip
2. После оформления заказа в CMS заказ автоматически создавался в личном кабинете MultiShip

<a name="wiki-example-step1">
### Шаг 1

Для начала интеграции корзинного виджета нужно получить код виджета в личном кабинете MultiShip ([здесь](https://multiship.ru/widgets/extended/?tab=3)). Код будет вида

```html
<script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
<script src="http://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>  
```

После вставки этого кода на нужную страницу можно начинать работать с виджетом через глобальный объект [mswidget](#mswidget)

Сначала разберемся с пунктом 1 задачи. Нам бы хотелось, чтобы в блоке "Доставка" был пункт "Доставка MultiShip", при нажатии на который открывался бы виджет.

Осуществляем инициализацию корзинного виджета на странице с помощью метода [initCartWidget](#mswidget.methods.initCartWidget).

```html
  <script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({})
    })
  </script>
```

Открытие виджета осуществляется вызовом метода [open](#CartWidget.methods.open). Для удобства этот метод будет вызван при клике на любой элемент, у которого есть атрибут **data-mswidget-open**.

Руководствуясь этим, добавим нужный элемент в разметку.

```html
<div><label data-mswidget-open><input type="radio" name="delivery">Доставка Multiship</label></div>
```

<a name="wiki-cart_widget_example"></a>
Однако при нажатии на этот элемент пока ничего не произойдет. Мы передали в [initCartWidget](#mswidget.methods.initCartWidget) пустой объект, а для открытия виджета некоторые параметры необходимы. Ниже приведена инициализация виджета с минимальным набором параметров, необходимых для открытия виджета и отображения вариантов доставки.

```html
  <script type="text/javascript">
    mswidget.ready(function(){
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

        //id элемента-контейнера
        'el': 'mswidget',

        //габариты 1 единицы усредненного товара
        'length': 10,
        'width': 10,
        'height': 10,

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return cart.quantity },

        //общий вес товаров в корзине
        'weight': function () { return cart.weight },

        //общая стоимость товаров в корзине
        'cost': function () { return cart.cost },
      })
    })
  </script>
```

Описание каждого параметра есть в разделе [Параметры инициализации корзинного виджета](#CartWidget.parameters). Обратите внимание, что в примере используется условный объект `cart`, содержащий информацию о товарах в корзине. В реальной ситуации способ получения этой информации будет зависеть от возможностей конкретной CMS, в которую осуществляется интеграция.

Обратите внимание, что jQuery вызывается через переменную `ms$`. Это экземпляр jQuery версии 1.9.1, всегда доступный в этой переменной, если на странице есть код корзинного виджета.

HTML:

```html
<body>
<form action="/success.html">
  <fieldset style="float:left">
    <legend>Получатель</legend>
    <div><input type="text" name="name" placeholder="имя" id="name"></div>
    <div><input type="text" name="surname" placeholder="фамилия" id="surname"></div>
    <div><input type="text" name="phone" placeholder="телефон" id="phone"></div>
    <div><input type="text" name="city" placeholder="город" id="city"></div>
  </fieldset>
  <div style="float:left">
    <fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
      <!-- атрибут data-mswidget-open обеспечивает открытие виджета при клике на элемент -->
      <div><label data-mswidget-open><input type="radio" name="delivery">Доставка Multiship</label></div>
    </fieldset>
    <fieldset>
      <legend>Оплата</legend>
      <div><label><input type="radio" name="payment">Наличными при получении</label></div>
      <div><label><input type="radio" name="payment">Оплата Webmoney</label></div>
    </fieldset>
    <div><input type="submit" value="оформить заказ"></div>
  </div>
</form>
<!-- Элемент-контейнер виджета. Класс ms-widget-modal обеспечивает отображение виджета в модальном окне -->
<div id="mswidget" class="ms-widget-modal"></div>
</body>
```

<a name="wiki-example-step2">
### Шаг 2

Добавим еще несколько функций:

* Передача габаритов и количества по каждой товарной позиции для точного расчета стоимости
* Заполнение поля "Город" при автоопределении города (если пользователь открыл виджет, не указав город самостоятельно)
* Отображение текстового описания выбранного варианта доставки
* Закрытие виджета при выборе варианта доставки
* Снятие выбора с радиокнопки "Доставка Multiship" при закрытии виджета, если ни один вариант доставки не выбран
* Очистка текстового описания варианта доставки из виджета, если выбран вариант "Доставка интернет-магазина"
* Автодополнение поля "Город"


```html
  <script type="text/javascript">
    mswidget.ready(function(){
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

        //id элемента-контейнера
        'el': 'mswidget',

        //габариты 1 единицы усредненного товара
        'length': 10,
        'width': 10,
        'height': 10,

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return cart.quantity },

        //общий вес товаров в корзине
        'weight': function () { return cart.weight },

        //общая стоимость товаров в корзине
        'cost': function () { return cart.cost },

        //габариты и количество по каждому товару в корзине
        'itemsDimensions': function () {return [
          [10,15,10,2],
          [20,15,5,1]
        ]},

        //обработка автоматически определенного города
        'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

        //обработка смены варианта доставки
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

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('#ms_delivery')) {
              mswidget.cartWidget.setDeliveryVariant(null);
            }
          })
        },

        //снятие выбора с варианта доставки Multiship (настроенного в CMS)
        'unSelectMsVariant': function () { ms$('#ms_delivery').prop('checked', false) },

        //автодополнение
        'autocomplete': ['city'],
        'cityEl': '#city',
      })
    })
  </script>
```

```html
<body>
<form action="/success.html">
  <fieldset style="float:left">
    <legend>Получатель</legend>
    <div><input type="text" name="name" placeholder="имя" id="name"></div>
    <div><input type="text" name="surname" placeholder="фамилия" id="surname"></div>
    <div><input type="text" name="phone" placeholder="телефон" id="phone"></div>
    <div><input type="text" name="city" placeholder="город" id="city"></div>
  </fieldset>
  <div style="float:left">
    <fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
      <!-- атрибут data-mswidget-open обеспечивает открытие виджета при клике на элемент -->
      <div><label data-mswidget-open><input type="radio" name="delivery" id="ms_delivery">Доставка Multiship</label></div>
      <p id="delivery_description"></p>
    </fieldset>
    <fieldset>
      <legend>Оплата</legend>
      <div><label><input type="radio" name="payment">Наличными при получении</label></div>
      <div><label><input type="radio" name="payment">Оплата Webmoney</label></div>
    </fieldset>
    <div><input type="submit" value="оформить заказ"></div>
  </div>
</form>
<!-- Элемент-контейнер виджета. Класс ms-widget-modal обеспечивает отображение виджета в модальном окне -->
<div id="mswidget" class="ms-widget-modal"></div>
</body>
```

<a name="wiki-example-step3">
### Шаг 3

На данный момент реализована возможность выбора вариантов доставки из виджета. Теперь требуется реализовать автоматическое создание заказа.

Для успешного создания заказа необходимы следующие данные:

* Имя \*
* Фамилия \*
* Телефон \*
* Улица \*
* Дом \*
* Индекс \*
* Выбранный способ оплаты
* Товарные позиции заказа

Механизм создания заказа через виджет работает следующим образом:

1. При оформлении заказа вызывается метод [createOrder](#MsOrder.methods.createOrder), который собирает данные о заказе, валидирует их и сохраняет во временное хранилище (cookie)
2. Когда все данные собраны, и точно известно, что заказ создан в CMS, необходимо вызвать метод [confirmOrder](#MsOrder.methods.confirmOrder). Например, он может быть вызван на той странице, на которую идет переадресация после успешного оформления заказа клиентом.

Алгоритм в примере будет следующий:

* Скрываем кнопку "Оформить заказ"
* Создаем такую же кнопку с виду, но с type="button" и атрибутом **data-mswidget-createorder**. Если у любого элемента на странице есть такой атрибут, то клик по элементу вызовет метод [createOrder](#MsOrder.methods.createOrder)
* После успешного выполнения метода createOrder, делаем submit формы заказа, после чего пользователь попадает на страницу успешного оформления заказа
* На страницу успешного оформления заказа будет встроен код виджета, который вызывает метод [confirmOrder](#MsOrder.methods.confirmOrder)

После внесения необходимых изменений, код выглядит следующим образом:

```html
  <script type="text/javascript">
    mswidget.ready(function(){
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

        //id элемента-контейнера
        'el': 'mswidget',

        //габариты 1 единицы усредненного товара
        'length': 10,
        'width': 10,
        'height': 10,

        //общее количество товаров в корзине
        'totalItemsQuantity': function () { return cart.quantity },

        //общий вес товаров в корзине
        'weight': function () { return cart.weight },

        //общая стоимость товаров в корзине
        'cost': function () { return cart.cost },

        //габариты и количество по каждому товару в корзине
        'itemsDimensions': function () {return [
          [10,15,10,2],
          [20,15,5,1]
        ]},

        //обработка автоматически определенного города
        'setCity': function (city, region) { ms$('#city').val(city + ', ' + region) },

        //обработка смены варианта доставки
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

        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //при клике на радиокнопку, если это не радиокнопка "Доставка Multiship", сбрасываем выбранную доставку
          //в виджете
          ms$(document).on('click', 'input:radio[name="delivery"]', function () {
            if (ms$(this).not('#ms_delivery')) {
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
        'unSelectMsVariant': function () { ms$('#ms_delivery').prop('checked', false) },

        //автодополнение
        'autocomplete': ['city', 'street', 'index'],
        'cityEl': '#city',
        'streetEl': '#street',
        'houseEl': '#house',
        'indexEl': '#index',

        //создавать заказ в cookie для его последующего создания в MultiShip только если выбрана доставка MultiShip
        'createOrderFlag': function () { return ms$('#ms_delivery').is(':checked') },

        //необходимые для создания заказа поля
        //возможно указывать и другие поля, см. объект Order в MultiShip SDK
        'order': {
          //имя, фамилия, телефон, улица, дом, индекс
          'recipient_first_name': function () { return ms$('#name').val() },
          'recipient_last_name': function () { return ms$('#surname').val() },
          'recipient_phone': function () { return ms$('#phone').val() },
          'deliverypoint_street': function () { return ms$('#street').val() },
          'deliverypoint_house': function () { return ms$('#house').val() },
          'deliverypoint_index': function () { return ms$('#index').val() },

          //выбранный метод оплаты
          'order_payment_method': function () {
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

          //товарные позиции в заказе (возможные )
          //возможно указывать и другие поля, см. объект OrderItem в MultiShip SDK
          'order_items': function () {
            var items = [];
            items.push({
              'orderitem_name': 'Товар 1',
              'orderitem_quantity': 2,
              'orderitem_cost': 100
            });
            items.push({
              'orderitem_name': 'Товар 2',
              'orderitem_quantity': 1,
              'orderitem_cost': 200
            });
            return items;
          }
        },

        //id элемента для вывода ошибок валидации. Вместо него можно указать параметр onValidationEnd, для кастомизации
        //вывода ошибок
        'errorsEl': 'ms_errors',

        //запустить сабмит формы, когда валидация успешно прошла и заказ создан в cookie,
        //либо если createOrderFlag вернул false
        'runOrderCreation': function () { ms$('form#order').submit() }
      })
    })
  </script>
```

HTML:

```html
<body>
<!-- элемент для отображения ошибок валидации -->
<div id="ms_errors"></div>
<form action="/success.html" id="order">
  <fieldset style="float:left">
    <legend>Получатель</legend>
    <div><input type="text" name="name" placeholder="имя" id="name"></div>
    <div><input type="text" name="surname" placeholder="фамилия" id="surname"></div>
    <div><input type="text" name="phone" placeholder="телефон" id="phone"></div>
    <div><input type="text" name="city" placeholder="город" id="city"></div>
  </fieldset>
  <div style="float:left">
    <fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
      <!-- атрибут data-mswidget-open обеспечивает открытие виджета при клике на элемент -->
      <div><label data-mswidget-open><input type="radio" name="delivery" id="ms_delivery">Доставка Multiship</label></div>
      <p id="delivery_description"></p>
    </fieldset>
    <fieldset>
      <legend>Оплата</legend>
      <div><label><input type="radio" name="payment" id="payment_cash" checked="checked">Наличными при получении</label></div>
      <div><label><input type="radio" name="payment">Оплата Webmoney</label></div>
    </fieldset>
    <!-- Заменяем кнопку оформления заказа -->
    <!--<div><input type="submit" value="оформить заказ"></div>-->
    <div><input type="button" value="оформить заказ" data-mswidget-createorder></div>
  </div>
</form>
<!-- Элемент-контейнер виджета. Класс ms-widget-modal обеспечивает отображение виджета в модальном окне -->
<div id="mswidget" class="ms-widget-modal"></div>
</body>
```

<a name="wiki-example-step4">
### Шаг 4

Осталось встроить код на страницу успешного оформления заказа, чтобы создать заказ в MultiShip методом [confirmOrder](#MsOrder.methods.confirmOrder)

виджет:

```html
  <script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //завершение загрузки корзинного виджета
        'onLoad': function () {
          //подтверждаем заказ, и передаем любые данные со страницы успешного оформления, если нужно
          //в данном случае, номер заказа (чтобы номер заказа в CMS и в MultiShip совпадал)
          mswidget.cartWidget.order.confirmOrder({'order_num': ms$('#order_num').text()})
              .done(function (data) {
                if (data.status == 'ok') {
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
  </script>
```

HTML:

```html
<body>
Заказ успешно оформлен, номер заказа <span id="order_num">10500</span>
</body>
```

<a name="wiki-widget-api">
## API виджета

<a name="wiki-mswidget"></a>
### mswidget 

#### Методы

* **ready(callback)**

  Входные параметры:

  * *Function* **callback**

  Возвращает: -

  Описание: обеспечивает выполнение **callback** по готовности основного объекта [mswidget](#mswidget). Вызовы любых других методов должны быть выполнены внутри callback.

    Пример: 
```javascript
mswidget.ready(function(){alert('Виджет загружен')})
```

<a name="wiki-mswidget.methods.initCartWidget"></a>
* **initCartWidget(params)** 

    Входные параметры:

    * *Object* **params** - набор конфигурационных параметров корзинного виджета. [См. описание параметров корзинного виджета](#CartWidget.parameters)

    Возвращает: <a href="http://api.jquery.com/Types/#Promise" target="_blank">*jQuery Promise*</a>

    Описание: асинхронно инициализирует корзинный виджет, записывает его экземпляр в свойство [cartWidget](#mswidget.property.cartWidget)

    Пример: [Пример инициализации корзинного виджета](#cart_widget_example)

<a name="wiki-mswidget.methods.setCity"></a>
* **setCity(city)**

    Входные параметры:

    * *Object* **city** - объект, определяющий город, в который будет осуществляться доставка. Пример: `{'value': 'Москва'}`, `{'value': 'Киров, Кировская область', 'location_id': 29}`

    Возвращает: -

    Описание: устанавливает город, в который будет осуществляться доставка

    Пример:
```javascript
mswidget.setCity({'value': 'Москва'})
```

Свойства

<a name="wiki-mswidget.property.cartWidget"></a>
* **cartWidget** 

    Значение: *CartWidget*

    Описание: экземпляр класса [CartWidget](#CartWidget). Устанавливается после вызова метода [initCartWidget](#mswidget.methods.initCartWidget)

<a name="wiki-CartWidget"></a>
### CartWidget(params)

<a name="wiki-CartWidget.parameters"></a>
#### Параметры конструктора

* *Object* **params** - параметры конфигурации виджета.

    Возможные параметры:

Имя | Тип | Описание | Входные параметры | Возвращаемые значения
--- | --- | --- | --- | --- 
autocomplete<a name="wiki-CartWidget.parameters.autocomplete"></a> | _Array_ of _String_| Параметр, отвечающий за настройку автодополнения. Массив типов автодополнений, которые будут применяться в конкретном виджете.<br> Типы автодополнения: <ul><li>city (автодополнение города)</li><li>street (автодополнение улицы)</li><li>index (автоопределение индекса)</li></ul> См. также: [cityEl](#CartWidget.parameters.cityEl), [streetEl](#CartWidget.parameters.streetEl), [houseEl](#CartWidget.parameters.houseEl), [indexEl](#CartWidget.parameters.indexEl) <br> Пример: `['city', 'street', 'index']`| - | -
cityEl<a name="wiki-CartWidget.parameters.cityEl"></a> | _String_ | jQuery-selector поля, к которому будет применено автодополнение по городу. <br> См.также: [autocomplete](#CartWidget.parameters.autocomplete) <br> Пример: `'#input_city'`  | - | -
cost<a name="wiki-CartWidget.parameters.cost"></a> | _Function_ | Функция, которая должна вернуть общую стоимость заказа <br> Пример: `function () { return cart.totalCost}`  | - | _Number_
createOrderFlag<a name="wiki-CartWidget.parameters.createOrderFlag"></a> | _Function_ | Функция, определяющая, будет ли запущена внутренняя валидация виджета и последующее создание временного заказа в cookie, либо же будет сразу запущено создание заказа в CMS (например, если выбран один из вариантов доставки, не относящихся к вариантам доставки MultiShip, в таком случае создавать заказ в MultiShip не нужно.) <br> См. также: [runOrderCreation](#CartWidget.parameters.runOrderCreation) <br> Пример: <pre><code>function () {</code><br> return $('#multiship_delivery').is(':checked')</code><br>}</pre>  | - | _Boolean_
el<a name="wiki-CartWidget.parameters.el"></a> | _String_ | ID элемента-контейнера виджета <br> Пример: `'mswidget'`  | - | -
errorsEl<a name="wiki-CartWidget.parameters.errorsEl"></a> | _String_ | ID элемента-контейнера для сообщений об ошибках внутренней валидации виджета<br> Пример: `'ms_errors'`  | - | -
getCity<a name="wiki-CartWidget.parameters.getCity"></a> | _Function_ | Функция, возвращающая город назначения в формате `{'value': 'Город' }` или `{'value': 'Город, Регион'}`. Если вернется false, город будет автоопределен. <br> Пример: <pre><code>function () {</code><br> return {'value': 'Москва, Московская область'}</code><br>}</pre>| - | _Object_ / _false_
height<a name="wiki-CartWidget.parameters.height"></a> | _Number_ | Высота одной единицы средней товарной позиции См. также: [length](#CartWidget.parameters.length), [width](#CartWidget.parameters.width)| - | -
houseEl<a name="wiki-CartWidget.parameters.houseEl"></a> | _String_ | jQuery-selector поля c номером дома (Увеличит точность автоопределения индекса). <br> См.также: [autocomplete](#CartWidget.parameters.autocomplete) <br> Пример: `'#input_house'`  | - | -
indexEl<a name="wiki-CartWidget.parameters.indexEl"></a> | _String_ | jQuery-selector поля, в которое будет записан автоматически определенный индекс. <br> См.также: [autocomplete](#CartWidget.parameters.autocomplete) <br> Пример: `'#input_index'`  | - | -
itemsDimensions<a name="wiki-CartWidget.parameters.itemsDimensions"></a> | _Array_ of _Array_ | Массив измерений товарных позиций в корзине. Формат каждого элемента массива: `[измерение, измерение, измерение, количество]` Например, в корзине 2 товара размерами 10х10х10 и 1 товар размерами 150х20х10, в таком случае значение данного параметра будет иметь вид `[ [10,10,10,2], [150,20,10,1] ]` | - | -
length<a name="wiki-CartWidget.parameters.length"></a> | _Number_ | Длина одной единицы средней товарной позиции См. также: [height](#CartWidget.parameters.height), [width](#CartWidget.parameters.width) | - | -
onDeliveryChange<a name="wiki-CartWidget.parameters.onDeliveryChange"></a> | _Function_ | Функция, вызывающаяся при каждой смене варианта доставки. На входе либо объект с данными о выбранном варианте, либо `null`, если произошел сброс выбора. <br> Пример: <pre><code>function (delivery) {</code><br><code> if (delivery !== null) { </code><br><code>  alert('Стоимость : ' + delivery.cost_with_rules)</code><br><code> }</code><br>}</pre> | _Object_ / _null_ | -
onLoad<a name="wiki-CartWidget.parameters.onLoad"></a> | _Function_ | Функция, вызывающаяся по завершению загрузки корзинного виджета. | - | -
order<a name="wiki-CartWidget.parameters.order"></a> | _Object_ | Объект заказа. Содержит поля, значения которых будут переданы в заказ в личном кабинете MultiShip. <br> Пример: см. [Подробное описание параметра order](http://docs.multiship.apiary.io/#createOrder) | - | -
runOrderCreation<a name="wiki-CartWidget.parameters.runOrderCreation"></a> | _Function_ | Данная функция должна обеспечивать запуск создания заказа в CMS. Т.е., либо это отправка формы на сервер (вызов события submit), либо вызов какой либо функции - зависит от конкретной CMS. <br> Пример: <pre>function () {ms$('#order_form').submit()}</pre> | - | -
selectMsVariant<a name="wiki-CartWidget.parameters.selectMsVariant"></a> | _Function_ | Данная функция должна осуществлять выбор нативного для CMS варианта доставки, обозначающего доставку MultiShip (если таковой вариант присутствует). Т.е., если, например, в корзине уже есть несколько вариантов доставки, и в административной панели CMS был добавлен еще один вариант "доставка MultiShip", для индикации того, что заказ будет доставлен через MultiShip.  <br> См.также: [unSelectMsVariant](#CartWidget.parameters.unSelectMsVariant) <br> Пример: <pre>function () {</code><br> ms$('#ms_delivery').prop('checked', true)</code><br>}</pre> | - | -
setCity<a name="wiki-CartWidget.parameters.setCity"></a> | _Function_ | Функция-обработчик для случая, когда город автоопределяется. Позволяет, например, установить значением поля "Город" авто-определенный город.  <br> Пример: <pre>function (city, region) {</code><br> ms$('#city').val(city + ', ' + region)</code><br>}</pre> | _String_ city, _String_ region | -
streetEl<a name="wiki-CartWidget.parameters.streetEl"></a> | _String_ | jQuery-selector поля, к которому будет применено автодополнение по улице. <br> См.также: [autocomplete](#CartWidget.parameters.autocomplete) <br> Пример: `'#input_street'`  | - | -
totalItemsQuantity<a name="wiki-CartWidget.parameters.totalItemsQuantity"></a> | _Function_ | Функция, возвращающая общее количество товаров в корзине. Источник зависит от конкретной CMS. Не требуется, если указан параметр [itemsDimensions](#CartWidget.parameters.itemsDimensions) <br> Пример: `function () {return cart.totalQuantity;}`  | - | _Number_
unSelectMsVariant<a name="wiki-CartWidget.parameters.unSelectMsVariant"></a> | _Function_ | Данная функция должна осуществлять снятие выбора с нативного для CMS варианта доставки, обозначающего доставку MultiShip (если таковой вариант присутствует). Т.е., если, например, в корзине уже есть несколько вариантов доставки, и в административной панели CMS был добавлен еще один вариант "доставка MultiShip", для индикации того, что заказ будет доставлен через MultiShip.  <br> См.также: [selectMsVariant](#CartWidget.parameters.selectMsVariant) <br> Пример: <pre>function () {</code><br> ms$('#ms_delivery').prop('checked', false)</code><br>}</pre> | - | -
weight<a name="wiki-CartWidget.parameters.weight"></a> | _Function_ | Функция, возвращающая общий количество товаров в корзине. Способ получения веса зависит от конкретной CMS. <br> Пример: `function () {return cart.totalWeight;}` | - | _Number_
width<a name="wiki-CartWidget.parameters.width"></a> | _Number_ | Ширина одной единицы средней товарной позиции См. также: [height](#CartWidget.parameters.height), [length](#CartWidget.parameters.length)  | - | -

<a name="wiki-CartWidget.methods"></a>
#### Методы

<a name="wiki-CartWidget.methods.open"></a>
* **open()**

    Входные параметры: -

    Возвращает: -

    Описание: Отображает модальное окно виджета с вариантами доставки (получает город и загружает их, после чего отображает, если открытие происходит в первый раз)

    Пример:
```javascript
mswidget.cartWidget.open()
```

<a name="wiki-MsOrder"></a>
### MsOrder

<a name="wiki-MsOrder.methods"></a>
#### Методы

<a name="wiki-MsOrder.methods.createOrder"></a>
* **createOrder()**

    Входные параметры: -

    Возвращает: <a href="http://api.jquery.com/Types/#Promise" target="_blank">*jQuery Promise*</a>

    Описание: Осуществляет проверку флага [createOrderFlag](#CartWidget.parameters.createOrderFlag), в случае истины собирает данные заказа ([order](#CartWidget.parameters.order)), осуществляет валидацию, и либо отображает ошибки, либо создает заказ в cookie, после чего запускает [runOrderCreation](#CartWidget.parameters.runOrderCreation). В случае, если значение [createOrderFlag](#CartWidget.parameters.createOrderFlag) - ложь, сразу запускает [runOrderCreation](#CartWidget.parameters.runOrderCreation)

    Пример:
```javascript
mswidget.cartWidget.order.createorder().done(function (created) {
  if (created) {
    console.log('Заказ успешно сохранен в cookie')
  } else {
    console.log('Ошибки валидации, заказ не сохранен в cookie')
  }
})
```

<a name="wiki-MsOrder.methods.confirmOrder"></a>
* **confirmOrder(orderData)**

    Входные параметры: _Object_ orderData

    Возвращает: <a href="http://api.jquery.com/Types/#Promise" target="_blank">*jQuery Promise*</a>

    Описание: Получает заказ из cookie, после чего отправляет запрос на его создание в MultiShip. Можно передать объект с полями (не обязательно), аналогичный объекту [order](#CartWidget.parameters.order). В случае если какие то поля уже заполнены, их значения будут перезаписаны новыми, и не будут предварительно валидироваться. Ответ, получаемый в Promise, идентичен ответу метода createOrder в openAPI MultiShip.

    Пример:
```javascriptg
mswidget.cartWidget.order.confirmOrder({'order_num': 501}).done(function (data) {
  if (data.status == 'ok') {
    console.log('Заказ успешно создан в MultiShip', data)
  } else {
    console.log('Заказ не создан', data)
  }
})
```