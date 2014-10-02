## 1. Корзинный виджет
Вариант № 1. Для деактивации корзинного виджета, необходимо отключить способ доставки, который был привязан к доставке MultiShip. В зависимости от используемой cms заходим в административную панель -> Доставка, ищем способ Доставка MultiShip и деактивируем его. 

Вариант № 2 (рекомендуется вместе с вариантом 1). Если интеграция виджета не привязана к какому либо способу доставки в административной панели, тогда необходимо закомментировать код в шаблоне (для редактирования файлов может понадобиться доступ к шаблонам сайта через административную панель или к ftp).

Было

```html

<fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
      <div><label data-mswidget-open><input type="radio" name="delivery" id="ms_delivery">Доставка     Multiship</label></div>
      <p id="delivery_description"></p>
</fieldset>

```


Стало

```html

<!--<fieldset>
      <legend>Доставка</legend>
      <div><label><input type="radio" name="delivery">Доставка интернет-магазина</label></div>
      <div><label data-mswidget-open><input type="radio" name="delivery" id="ms_delivery">Доставка     Multiship</label></div>
      <p id="delivery_description"></p>
</fieldset>-->

```

и весь блок кода начинающийся от  mswidget.ready(function(){ в файле шаблона, который отвечает за отображение страницы корзины (прим. checkout.php, checkout.html)

Было

```html
<script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //код виджета
      })
    })
</script>

```

Стало

```html
<!--<script type="text/javascript">
    mswidget.ready(function(){
      mswidget.initCartWidget({
        //код виджета
      })
    })
</script>-->

```

Также, необходимо, после деактивации виджета MultiShip, вернуть стандартную кнопку оформления заказа исходя из инструкции [Инструкция по интеграции](https://github.com/MultiShip/Widget/wiki/%D0%9A%D0%BE%D1%80%D0%B7%D0%B8%D0%BD%D0%BD%D1%8B%D0%B9-%D0%B2%D0%B8%D0%B4%D0%B6%D0%B5%D1%82-MultiShip)

в моменте

```html

<!-- Заменяем кнопку оформления заказа -->
<!--<div><input type="submit" value="оформить заказ"></div>-->
<div><input type="button" value="оформить заказ" data-mswidget-createorder></div>

```

необходимо произвести обратное действие - деактивировать кнопку с атрибутом data-mswidget-createorder и раскомментировать неактивный submit

## 2. Информационные виджеты
Информационные виджеты деактивируются только в файла-шаблонах страниц, на которых они расположены. 
Для деактивации виджетов в insales можно воспользоваться [инструкцией](http://support.multiship.ru/hc/ru/articles/200163547-%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%BF%D0%BE-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B5-%D0%B2%D0%B8%D0%B4%D0%B6%D0%B5%D1%82%D0%BE%D0%B2-%D0%BD%D0%B0-%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D0%B5-InSales)

Закомментировать виджет можно поставив спецсимволы в начале и в конце блока кода виджета:

Было

```html

<meta name="msWidgetData" id="---" content="" data-sender_id="---" data-weight="2" data-cost="0" data-height="15" data-length="20" data-width="30" data-city_from="Москва" data-css_name="1392190538" data-tpl_name="1392190538" data-container_tag_id="d7d30e55ce1d220e2c678501d6a4bb" data-resource_id="---" data-resource_key="---" data-method_key="---"></meta><!--[if lt IE 9]><script>document.createElement("msw");</script><![endif]-->
<script src="https://multiship.ru/---" charset="utf-8"></script>
<msw id="---" class="ms-widget-container"></msw>

```

Стало

```html

<!-- <meta name="msWidgetData" id="---" content="" data-sender_id="---" data-weight="2" data-cost="0" data-height="15" data-length="20" data-width="30" data-city_from="Москва" data-css_name="1392190538" data-tpl_name="1392190538" data-container_tag_id="c9ca4ccb3186988a630d681989569" data-resource_id="---" data-resource_key="----" data-method_key="---"></meta><!--[if lt IE 9]><script>document.createElement("msw");</script><![endif]-->
<!-- <script src="https://multiship.ru/---" charset="utf-8"></script> -->
<!-- <msw id="---" class="ms-widget-container"></msw> -->

```

После этого, виджет не будет отображаться на странице и его легко можно будет вернуть назад.

## 3. Модули. Все настройки находятся в администраторской части.
### Opencart. 

Дополнения -> Доставка -> Доставка через MultiShip, в правой части "Изменить", далее изменить на "Отключено". Сохранить.
![](http://i.imgur.com/Hzohz8P.png)

### Bitrix. 
Магазин -> Настройки -> Службы доставки -> Автоматизированные, выбрать галочкой MultiShip, далее выбрать Действия -> Деактивировать -> Применить
![](http://i.imgur.com/h0VBrsw.png)

### Magento. 
Система -> Конфигурация -> Методы доставки -> Multiship, жмем "Отключиться"
![](http://i.imgur.com/irJPbxs.png)

### Insales.
Приложения -> Установленные -> MultiShip (нажать на иконку удаления)
![](http://i.imgur.com/ACohjlH.png)

### WebAsyst ShopScript 5.
Магазин -> Настройки -> Доставка -> Доставка MultiShip, снять галочку Включено (Enabled), сохранить
![](http://i.imgur.com/TZ2QYKi.png)