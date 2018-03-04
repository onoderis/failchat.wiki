Эта инструкция предназначена для старого OBS classic, инструкция для OBS Studio [здесь](https://github.com/onoderis/failchat/wiki/%D0%97%D0%B0%D1%85%D0%B2%D0%B0%D1%82-%D1%87%D0%B0%D1%82%D0%B0-%D0%B2-OBS-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-BrowserSource)


1. Установить плагин
  * [Скачать плагин](https://obsproject.com/forum/resources/clr-browser-source-plugin.22/) (64/32-битную версию) и скопировать его в соответствующую папку в /OBS/Plugins/
  * [Установить MS Visual C++ 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40784)
  * [Установить .NET 4.5.x](http://www.microsoft.com/en-us/download/details.aspx?id=42643)
2. Настроить источник захвата
  * Добавить источник CLR Browser  
  ![Устройство захвата](http://i.imgur.com/ymvuzWr.png)
  
  
  * В настройках в поле URL выбрать html файл, который находится в папке со скином (в данном случае я использую стандартный скин) 
![plugin settings](http://i.imgur.com/yFGV0sr.png)


  * Здесь же настраивается высота и ширина чата, а так же прозрачность всего чата
  * Во вкладке CSS удаляете всё содержимое
![Empty css](http://i.imgur.com/9kMYaYp.png)


  * Нажимаете ОК, чат готов к работе


### Дополнительно
Во вкладке CSS можно изменять внешний вид чата, добавляя свои стили

**Сделать фон прозрачным:**
```css
body {
  background-color: transparent;
}
```

**Изменить цвет фона**  
```css
body {
  background-color: #F5A2A5;
}
```
Цвет можете выбрать, например, здесь [http://www.colorpicker.com](http://www.colorpicker.com) (значение сверху)


**Изменить размер шрифта**
```css
.message span {
  font-size: 18px; 
}
```