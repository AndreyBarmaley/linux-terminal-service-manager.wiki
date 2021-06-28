На каждое клиентское подключение запускается отдельный **ltsm_connector**  

Настройка заключается в регистрации службы как **unit** для **systemd**,  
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
| encodings         | status
|:------------------|:-------
| RAW               | +
| RRE               | +
| CORRE             | +
| ZLIB              | +
| HEXTILE/ZLIBHEX   | +
| TRLE/ZRLE         | +

# TLS
VenCrypt **TLSNone** and **X509None** level supported.

# RDP
in development

# Дополнительно
Так же через коннектор есть возможность отрисовывать дополнительные графические примитивы, например для информирования сессии  
![screenshot_20210519_161902](https://user-images.githubusercontent.com/8620726/118780473-9bd75200-b87b-11eb-81e0-fe8c5a29ba5a.png)
