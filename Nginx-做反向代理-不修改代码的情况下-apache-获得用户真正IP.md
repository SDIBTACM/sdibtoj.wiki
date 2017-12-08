启用apache 模块 remoteip
在 /etc/apache2/mods-enabled/remoteip.conf 增加以下内容
``` BASH
RemoteIPHeader X-Forwarded-For
RemoteIPInternalProxy 127.0.0.1 ::1

```
重启apache 即可