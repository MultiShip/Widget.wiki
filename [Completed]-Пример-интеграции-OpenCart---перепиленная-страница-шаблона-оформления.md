**cms**: CMS OpenCart

Свой способ доставки в OpenCart из админки создать невозможно, поэтому создаем с помощью добавления новых файлов. Создаем свой способ доставки MultiShip на основании существующего способа Flat (некоторые моменты создания способа были взяты здесь - http://www.cleverscript.ru/cms/opencart/79-opencart-shipment-method.html#.U1e6q58Qsik)

1. admin/language/russian/shipping/
копируем файл flat.php и переименовываем его в multiship.php заменяем в нем все нужные значения
2. admin/controller/shipping/
копируем файл flat.php и переименовываем его в multiship.php Это контроллер модуля! В нем заменяем все flat на multiship, а также переименовываем имя класса контроллера с class ControllerShippingFlat на ControllerShippingMultiship
3. admin/view/template/shipping/
копируем файл flat.tpl и переименовываем его в multiship.tpl и заменяем в нем все упоминания flat на multiship (или свое).
4. catalog/model/shipping/
копируем файл flat.php и переименовываем его в multiship.php Это модель модуля! В ней заменяем все flat на multiship, а также переименовываем имя класса модели с class ModelShippingFlat на ModelShippingMultiship
5. catalog/language/russian/shipping/
копируем файл flat.php и переименовываем его в multiship.php заменяем в нем все нужные значения.

После создания нового способа, он становится доступным в админке

![](http://i.imgur.com/lRk1L6p.png)

Далее редактируем шаблон оформления заказа, в данном случае переделанный под названием uniform, который находится в /catalog/view/theme/YOUR_THEME/template/checkout

