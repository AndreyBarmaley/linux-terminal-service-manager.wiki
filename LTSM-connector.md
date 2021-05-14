Настройка заключается в регистрации службы как unit для systemd,  
ltsm_connector_vnc@.service:
```
[Socket]
ListenStream=5900
Accept=yes

[Install]
WantedBy=sockets.target
```

и отдельно обработчика протокола VNC или RDP  
ltsm_connector_vnc.socket:
```
[Unit]
Description=LTSM connector
After=network.target ltsm_service.service

[Service]
Type=simple
ExecStart=/usr/local/sbin/LTSM_connector --type vnc
User=ltsm-xvfb
Group=ltsm-shm
StandardInput=socket
StandardOutput=socket

[Install]
WantedBy=multi-user.target
```

# VNC
| encodings | status
|:----------|:-------
| RAW       | +
| RRE       | +
| CORRE     | +
| HEXTILE   | +
| ZRLE      | in development

# RDP
not support, in development
