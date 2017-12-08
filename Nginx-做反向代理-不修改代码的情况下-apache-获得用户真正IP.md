+ 问题
  - 当服务器使用 nginx 做代理后, php 使用`$SERVER['REMOTE_ADDR']` 获取到的 ip 一直都是代理设置的 ip, 无法拿到用户真实访问的客户端 ip
+ 方案
  - 首先 nginx 中需要重新设置请求头信息, 这样之后我们可以从`HTTP_X_REAL_IP`中获取, 但是如何还是从REMOTE_ADDR获取呢？
  - 针对 apache 开启支持模块。对于 apache 1.3 & 2.2.x版本, 需要开启mod_rpaf, 并进行以下配置
   ```
   RPAFenable On
   RPAFsethostname On
   RPAFproxy_ips your_proxy_ip
   RPAFheader X-Forwarded-For
   ``` 
  - 针对 apache 2.4 and 2.5版本, 需要开启 mod_remoteip, 之后新增 conf 文件, 配置如下
   ```
   RemoteIPHeader X-Forwarded-For
   RemoteIPInternalProxy your_proxy_ip
   ```
  - 重启apache 即可