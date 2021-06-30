при подключении пользователя всегда обновляется файл,  
**$HOME/.ltsm/conninfo**:
```
LTSM_REMOTEADDR=192.168.100.101
LTSM_TYPECONN=vnc
```

на основании этой информации, можно автоматически организовать подключение удаленных ресурсов, принтеров через **CUPS**, звук через **pulse-audio**, достаточно воспользоваться механизмом autostart для выбранного Window Manager.  

так же при **реконнекте** в рабочую сессию необходимо отслеживать эти изменения, для этого можно воспользоваться утилитами **inotify-tools**  

пример скрипта мониторинга изменений:  
```
#!/bin/bash

INFO=${HOME}/.ltsm/conninfo

while inotifywait -q -e close_write ${INFO} > /dev/null 2>&1; do
    . ${INFO}

    echo ${LTSM_REMOTEADDR}
done

```