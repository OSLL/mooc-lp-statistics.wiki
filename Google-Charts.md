# Подключение диаграмм Google Charts
***

###  добавляем в `<head> ` или загружаем файл в static
`<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>`
  `<div id="chart_div"></div>`

 
### В JS пишем 
`google.charts.load('current', {packages: ['corechart', 'line']});`
`google.charts.setOnLoadCallback(drawCurveTypes); `
в качестве параметров указываем нужные типы диаграмм

### Функция
Функция имеет 3 переменных: 
* data - columns, rows
* options - подписи осей
* chart - сама диаграмма

### Примеры диаграмм
* [Временная зависимость](https://jsfiddle.net/chel_pavlyuk/kh37n7o2/)
* [Pie chart](https://jsfiddle.net/chel_pavlyuk/ym1w2g48/1/)

