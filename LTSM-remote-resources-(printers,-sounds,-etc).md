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

while inotifywait -qq -e close_write ${INFO}; do
    . ${INFO}

    echo ${LTSM_REMOTEADDR}
    # добавить реконнект на удаленный ресурс
done

```

### pulseaudio redirect
sound redirect on:  
```
pax11publish -e -S client-hostname
```

sound redirect off:
```
pax11publish -e -r
```
