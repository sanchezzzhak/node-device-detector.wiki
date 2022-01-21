Это руководство предназначено для разработчиков текущего пакета.

* 1 клонировать репозиторий
* 2 установить зависимости через npm install
* 3 запустить скрипт из папки tests/tools
~~~
node report-test-files-ua.js "/src/www/scan-logs/" "/src/www/node-device-detector/tests/fixtures/" > ua_not_exist_tests.log
~~~
Если нужно проверить 1 файл логов
~~~
node report-test-files-ua.js "/src/www/scan-logs/file-useragent.log" "/src/www/node-device-detector/tests/fixtures/" > ua_not_exist_tests.log
~~~

В файле мы получим агенты, которых нету в тестах и которые не определены.
