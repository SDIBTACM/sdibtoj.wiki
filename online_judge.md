/etc/nginx/sites-enabled下面：

```
upstream judgeonline { 
	server 127.0.0.1:8081;
}

upstream vjudge {
	server 127.0.0.1:8082;
}

server {
	listen 80;
	server_name 	    acm.sdibt.edu.cn;
	root 	            /home/web/www/JudgeOnline;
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