Ограничение прав реализуется через группы, рекомендуемая схема групп:  
```
groupadd -r ltsm-shm
groupadd -r ltsm-dbus
groupadd -r ltsm-auth
useradd -c "LTSM xvfb user" -d /var/lib/ltsm -g ltsm-shm -G ltsm-auth,ltsm-dbus -l -m -N -r -s /sbin/nologin ltsm-xvfb
```

группа ltsm-shm используется для ограничения прав доступа на shm между ltsm_connector и xvfb если их разделить по отдельным системным пользователям  
группа ltsm-dbus используется для ограничения прав доступа на шину dbus ltsm.manager.service  
группа ltsm-auth используется для ограничения прав доступа на xauthfile для сессий пользователей  
пользователь ltsm-xvfb для сервиса ltsm_connector и xvfb, их можно разделить но в системном xvfb доступ к shm ограничен с правами 600  
