/etc/nginx/sites-enabled下面online_judge：

```
upstream judgeonline { 
	server 127.0.0.1:xxx;
}

upstream vjudge {
	server 127.0.0.1:xxx;
}

server {
	listen 80;
	server_name 	    acm.xxx.xxx.xxx;
	root 	            /var/www/html/JudgeOnline;
	index 		    index.htm index.html index.php;

	proxy_http_version  1.1;
	proxy_set_header    Connetion        "";
	proxy_set_header    Host             $host;
	proxy_set_header    X-Real-IP        $remote_addr;
	proxy_set_header    X-Forwarded-For  $proxy_add_x_forwarded_for;

	location / {
		proxy_pass http://judgeonline;
	}

	location /vjudge/ {
		proxy_pass http://vjudge;
	}
}

```