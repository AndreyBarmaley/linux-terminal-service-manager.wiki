Для администрирования сессий пользователей разработана программа **LTSM_sessions**  
Реализованный функционал:
  - Отключение удаленного коннекта, пользовательская сессия переводится в статус **offline**  
  - Выключение сеанса, пользовательская сессия удаляется
  - Отправка сообщения, см ниже  
  - Подключение к сессиям пользователей через дополнительную программу **LTSM_sdl2x11**  
  - Изменение параметров выбранной сессии (политику подключения и время жизни сессии)

![ltsm_session](https://user-images.githubusercontent.com/8620726/119793454-23e5d900-bec6-11eb-9978-ee31f44360ae.png)

# Отправка сообщения
При отправке сообщения создается файл в профиле пользователя **$HOME/.ltsm/messages/**,  
используя штатные утилиты **zenity** и **inotify-tools** можно организовать вывод сообщений в любом графическом окружении.  

пример скрипта ожидания системных сообщений:
```
#!/bin/bash

SPOOL=${HOME}/.ltsm/messages

while true; do
    FILE=$(inotifywait -q -e close_write ${SPOOL} | awk '{ print $1"/"$3 }')

    if [ -f ${FILE} ]; then
        MSG=$(cat ${FILE})
        zenity --info --no-wrap --text "${MSG}"
        rm -f ${FILE}
    fi
done
```

# Подключение к сессиям LTSM_sdl2x11
Дополнительные аргументы запуска: **--auth** [authfile] **--display** [num] **--scale** [WidthxHeight] подставляются автоматически при запуске из LSTM_sessions  

Для доступа к **authfile** выбранной сессии необходимы права на группу **ltsm-auth**,  
см [информацию по группам](https://github.com/AndreyBarmaley/linux-terminal-service-manager/wiki/LTSM-security-settings)  

![ltsm_show_session](https://user-images.githubusercontent.com/8620726/123924343-67c27700-d979-11eb-9802-723d043f9f6f.png)  
