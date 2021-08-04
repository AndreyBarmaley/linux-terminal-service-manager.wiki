| dbus method              | input     | output    | description
|:-------------------------|:---------:|:---------:|------------
| busGetServiceVersion     |           | i:version | версия сервиса
| busShutdownConnector     | i:display | b:result  | отключить коннектор, сессия пользователя переводится в sleep
| busShutdownDisplay       | i:display | b:result  | остановить сессию пользователя
| busSendMessage           | i:display, s:message | b:result | отправка сообщения в сессию пользователя
| busSetDebugLevel         | s:level   | b:result  | установить уровень отладки сервиса (info,debug)
| busSetSessionDurationSec |i:display,u:duration | b:result | установить продолжительность сессии пользователя в сек 
| busSetSessionPolicy      | i:diplay,s:policy | b:result | установить политику подключения сессии пользователя (authlock,authtake,authshare)
| busConnectorAlive        | i:display | b:result  | проверка текущего соединения



