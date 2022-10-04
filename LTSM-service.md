Настройка заключается в регистрации службы как unit для systemd,  
ltsm_service.service:
```
[Unit]
Description=LTSM service

[Service]
ExecStart=/usr/local/sbin/LTSM_service

PrivateDevices=true
ProtectSystem=full
CapabilityBoundingSet=CAP_KILL CAP_CHOWN CAP_SETUID CAP_SETGID CAP_SYSLOG CAP_DAC_OVERRIDE CAP_DAC_READ_SEARCH

[Install]
WantedBy=multi-user.target
```

служба запускается с правами root, является менеждером dbus ltsm.manager.service,
ltsm.manager.service.conf:
```
<!DOCTYPE busconfig PUBLIC "-//freedesktop//DTD D-BUS Bus Configuration 1.0//EN"
        "http://www.freedesktop.org/standards/dbus/1.0/busconfig.dtd">
<busconfig>
    <policy user="root">
        <allow own="ltsm.manager.service" />
        <allow send_destination="ltsm.manager.service" />
        <allow send_interface="ltsm.manager.service" />
    </policy>

    <policy group="ltsm-dbus">
        <allow send_destination="ltsm.manager.service" />
    </policy>
</busconfig>
```
доступ **не должен быть публичным**!  
соответсвенно в указанную группу ltsm-dbus нужно добавить пользователя службы ltsm_connector и администратора системы LTSM  

большинством параметров службы можно управлять через утилиту dbus-send
