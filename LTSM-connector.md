На каждое клиентское подключение запускается отдельный **ltsm_connector**  
## VNC
Настройка обработчика протокола VNC заключается в регистрации службы как **unit** для **systemd**,  
`ltsm_connector_vnc@.service`:
```
[Socket]
ListenStream=5900
Accept=yes

[Install]
WantedBy=sockets.target
```

`ltsm_connector_vnc.socket`:
```
[Unit]
Description=LTSM connector VNC
After=network.target ltsm_service.service

[Service]
Type=simple
ExecStart=-/usr/local/sbin/LTSM_connector --type vnc
User=ltsm-xvfb
Group=ltsm-shm
StandardInput=socket
StandardOutput=socket

PrivateDevices=true
ProtectSystem=full
CapabilityBoundingSet=CAP_IPC_LOCK CAP_SYSLOG CAP_DAC_OVERRIDE CAP_DAC_READ_SEARCH

[Install]
WantedBy=multi-user.target
```

#### Supported encodings:
* RAW
* RRE
* CORRE
* ZLIB
* HEXTILE/ZLIBHEX
* TRLE/ZRLE

#### TLS levels:
* VenCrypt **TLSNone**
* VenCrypt **X509None**

#### Clipboard support:
* primary
* secondary

Дополнительные параметры для конфигурации VNC смотрите в [настройках](https://github.com/AndreyBarmaley/linux-terminal-service-manager/wiki/LTSM-config-(full-description))  

## RDP
Настройка обработчика протокола RDP заключается в регистрации службы как **unit** для **systemd**,  
`ltsm_connector_rdp@.service`:
```
[Socket]
ListenStream=3389
Accept=yes

[Install]
WantedBy=sockets.target
```

`ltsm_connector_rdp.socket`:
```
[Unit]
Description=LTSM connector RDP
After=network.target ltsm_service.service

[Service]
Type=simple
ExecStart=-/usr/local/sbin/LTSM_connector --type rdp
User=ltsm-xvfb
Group=ltsm-shm
StandardInput=socket
StandardOutput=socket

PrivateDevices=true
ProtectSystem=full
CapabilityBoundingSet=CAP_IPC_LOCK CAP_SYSLOG CAP_DAC_OVERRIDE CAP_DAC_READ_SEARCH

[Install]
WantedBy=multi-user.target
```

#### Supported codecs
* Bitmap
* RemoteFX (not supported)
* NSCodes (not supported)

#### Clipboard support:
* not supported

Дополнительные параметры для конфигурации RDP смотрите в [настройках](https://github.com/AndreyBarmaley/linux-terminal-service-manager/wiki/LTSM-config-(full-description))  

## Дополнительно

#### XINET version
```
service rfb
{
  port            = 5900
  disable         = no
  flags           = REUSE
  socket_type     = stream
  wait            = no
  user            = ltsm-xvfb
  server          = /usr/local/sbin/LTSM_connector
  server_args     = --type vnc
}

service ms-wbt-server
{
  port            = 3389
  disable         = no
  flags           = REUSE
  socket_type     = stream
  wait            = no
  user            = ltsm-xvfb
  server          = /usr/local/sbin/LTSM_connector
  server_args     = --type rdp
}
```

Так же через коннектор есть возможность рисовать поверх сессии дополнительные графические примитивы, например для информирования  
![screenshot_20210519_161902](https://user-images.githubusercontent.com/8620726/118780473-9bd75200-b87b-11eb-81e0-fe8c5a29ba5a.png)
