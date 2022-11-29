## build server
```
mkdir build && cd build
cmake -DLTSM_BUILD_SERVER=on ..
make
```

## install
1. [create user](https://github.com/AndreyBarmaley/linux-terminal-service-manager/wiki/LTSM-security-settings) **xvfb-ltsm**  
2. copy [ltsm.manager.service.conf](https://github.com/AndreyBarmaley/linux-terminal-service-manager/blob/main/etc/dbus-1/ltsm.manager.service.conf) into dir: /etc/dbus-1/system.d  
3. copy [ltsm_service.service](https://github.com/AndreyBarmaley/linux-terminal-service-manager/blob/main/etc/systemd/ltsm_service.service) into dir: /etc/systemd/system and correct the parameter **ExecStart=**  
4. copy [ltsm_connector_vnc.socket](https://github.com/AndreyBarmaley/linux-terminal-service-manager/blob/main/etc/systemd/ltsm_connector_vnc.socket) and don't forget to open the port **5900**  
5. copy [ltsm_connector_vnc@.service](https://github.com/AndreyBarmaley/linux-terminal-service-manager/blob/main/etc/systemd/ltsm_connector_vnc%40.service) and correct the parameter **ExecStart=**  
6. create dir: /etc/ltsm, copy [config](https://github.com/AndreyBarmaley/linux-terminal-service-manager/tree/main/etc/ltsm) and check all parameters  
7. systemctl daemon-reload; systelctl start ltsm_service.service; systemctl start ltsm_connector_vnc.socket  
8. open journalctl and connect to the service  


The [start script](https://github.com/AndreyBarmaley/linux-terminal-service-manager/blob/main/etc/ltsm/xclients) is used for the user session.  
It runs an **icewm-session** that is from the **IceWM** project, I recommend it.  
