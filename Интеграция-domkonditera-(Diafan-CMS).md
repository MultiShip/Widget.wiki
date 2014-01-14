**cms**: Diafan CMS

### Изменения в коде

В файле **/themes/site.php**
Добавлен код виджета перед закрывающим тегом body
```html
<!-- Multiship Widget -->
  <script type="text/javascript" src="https://api-maps.yandex.ru/2.0/?load=package.standard,package.geoQuery&lang=ru-RU"></script>
  <script src="https://multiship.ru/widget/loader?resource_id=...&sid=...&key=..."></script>  
<!-- -->
```