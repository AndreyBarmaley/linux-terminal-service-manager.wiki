Общий конфигурационный файл для сервисов ltsm_service и ltsm_connector,
valid path: /etc/ltsm/config.json or /etc/ltsm.json

| option                   | value type | description
|:-------------------------|:----------:|:-----------
| service:debug            | string     | уровень отладочных сообщений в syslog (error,info,debug) для service службы
| connector:debug          | string     | уровень отладочных сообщений в syslog (error,info,debug) для коннектора
| logging:facility         | string     | user,local0-local7
| vnc:encoding:debug       | int        | уровень отладочных сообщений encodings для протокола vnc (0,1,2)
| vnc:encoding:threads     | int        | max количество threads используемых в encodings для протокола vnc (1,2,3,4, hardware_concurrency max)
| vnc:encoding:blacklist   | list       | black list для encodings
| vnc:gnutls:disable       | bool       | выключить gnutls, (по умолчанию false)
| vnc:gnutls:debug         | int        | уровень отладки gnutls (параметр для gnutls_global_set_log_level)
| vnc:gnutls:priority      | string     | набор алгоритмов для согласования протокола tls, (по умолчанию "NORMAL:+ANON-ECDH:+ANON-DH")
| vnc:gnutls:anonmode      | bool       | режим работы TLS туннеля: анонимный или x509
| vnc:gnutls:cafile        | string     | параметры x509 для коннектора vnc
| vnc:gnutls:crlfile       | string     | параметры x509 для коннектора vnc
| vnc:gnutls:certfile      | string     | параметры x509 для коннектора vnc
| vnc:gnutls:keyfile       | string     | параметры x509 для коннектора vnc
| vnc:clipboard            | boolean    | использовать clipboard
| vnc:kerberos:service     | string     | principal сервиса (по умолчанию TERMSRV)
| vnc:kerberos::keytab     | string     | хранилище ключа для сервиса (по умолчанию /etc/ltsm/termsrv.keytab)
| vnc:kerberos:trace       | string     | отпределяет переменную среды KRB5_TRACE
| rdp:wlog:level           | string     | уровень отладочных сообщений для протокола rdp trace,debug,info,warn,error,fatal,off (по умолчанию "error")
| rdp:security:rdp         | boolean    | поддержка уровня безопасности RDP (по умолчанию true)
| rdp:security:tls         | boolean    | поддержка уровня безопасности TLS (по умолчанию true)
| rdp:security:nla         | boolean    | поддержка уровня безопасности NLA (по умолчанию false)
| rdp:tls:level            | integer    | 1,2,3,4,5 (see [SSL_get_security_level](https://www.openssl.org/docs/man1.1.0/man3/SSL_get_security_level.html)) (по умолчанию 1)
| rdp:encryption:level     | string     | compatible, higth, low, fips (по умолчанию "compatible")
| rdp:server:certfile      | string     | параметры x509 для коннектора rdp
| rdp:server:keyfile       | string     | параметры x509 для коннектора rdp
| transfer:file:disabled   | boolean    | разаблокировать передачу фалов через drap&frop
| transfer:size:max        | integer    | ограничение на макс размер передаваемого файла в байтах
| transfer:group:only      | string     | разрешение только для группы
| channel:printer:format   | string     | формат расположения сокета на сервере
| channel:pulseaudio:format| string     | формат расположения сокета на сервере
| idle:timeout:login       | int        | количество секунд бездействия экрана авторизации
| idle:timeout:logout      | int        | длительность сессии пользователя в секундах
| idle:action:timeout      | integer    | таймаут бездействия
| idle:action:path         | string     | запуска программы по таймауту бездействия
| idle:action:args         | list       | аргументы программы
| group:shm                | string     | группа доступа для пользователя сервиса ltsm_connector и Xvfb
| group:auth               | string     | группа доступа для Xvfb xauthfiles, для администраторов
| user:xvfb                | string     | пользователь для службы ltsm_connector и Xvfb
| pam:service              | string     | сервис авторизации в через PAM
| access:group             | string     | фильтр разрешенных logins по группе
| access:uid:min           | int        | фильтр uid для списка разрешенных logins
| access:uid:max           | int        | фильтр uid для списка разрешенных logins
| access:users             | list       | фильтр разрешенных logins списком
| helper:autocomplete      | bool       | разрешить автодополнения для logins
| helper:dateformat        | string     | формат даты/времени для диалога авторизации
| helper:title             | string     | заголовок окна
| login:failures_count     | int        | количество неудачных попыток авторизации
| session:policy           | string     | политика авторизации в сессию: authlock, authtake, authshare
| zenity:path              | string     | утилита диалога (/usr/bin/zenity)
| default:width            | int        | ширина экрана для Xfvb
| default:height           | int        | высота экрана для Xvfb
| display:min              | int        | нижняя граница нумерации displays
| display:max              | int        | верхняя граница нумерации displays (limits = display:max - display:min)
| display:solid            | string     | default background color
| xauth:file               | string     | формат файла авторизации X11 (возможные замены %{pid}, %{display})
| session:connect          | string     | скрипт выполняется с правами пользователя при коннекте в сессию, (переменные подстановки %{display}, %{user})
| session:disconnect       | string     | скрипт выполняется с правами пользователя при отключении сеанса, (переменные подстановки %{display}, %{user})
| system:logon             | string     | скрипт выполняется с системными правами, при входе пользователя в новую сессию, (рекомендуемое значение: "/usr/bin/sessreg -a -l :%{display} %{user}")
| system:logoff            | string     | скрипт выполняется с системными правами, при выходе пользователя из рабочей сессии, (рекомендуемое значение: "/usr/bin/sessreg -d -l :%{display} %{user}")
| system:connect           | string     | скрипт выполняется с системными правами, при коннекте в сессию, (переменные подстановки %{display}, %{user})
| system:disconnect        | string     | скрипт выполняется с системными правами, при отключении сеанса, (переменные подстановки %{display}, %{user})

# Политика авторизации
 **authlock** - при успешной авторизации, если сессия используется уже с другого адреса, вы получите ошибку **session busy, from <ipaddress>**  
 **authtake** - при успешной авторизации предыдущий коннект закрывается  
 **authshare** - разрешен доступ к экрану для множественных коннектов  
