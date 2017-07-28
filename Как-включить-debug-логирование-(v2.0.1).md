## Запуск приложения через командную строку Windows
1. Нажмите `Shift+R`, введите `cmd` и нажмите ОК
2. `cd C:\myprograms\failchat` здесь вы указываете путь где лежит приложение
3. `start javaw -jar failchat-2.0.1.jar --failchat-debug --root-debug`

После этого приложение начнёт писать debug логи в файл log/failchat.log.  
Перед тем как отправить логи, лучше сжать их например в zip архив.