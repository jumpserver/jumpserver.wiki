### Nginx wss Configure 

* 需要修改 Nginx 配置文件中的xxxxxxxxx 部分

   > user    nginx;

   > worker_processes        1;

   > pid     /var/run/nginx.pid;

   > events {

   > worker_connections  1024;
   > }

   > http {

   > include       mime.types;

   > default_type  application/octet-stream;

   > log_format  jumpserver  '$host $remote_addr - $remote_user [$time_local] 

   >                        "$request" $status $upstream_status $body_bytes_sent

   >                        "$http_referer" "$http_user_agent" "$http_x_forwarded_for"

   >                         $ssl_protocol $ssl_cipher $upstream_addr $request_time

   >                         $upstream_response_time'; 

   > server {

   > listen 443;

   > server_name xxxxx;

   > server_name_in_redirect off;

   > access_log /var/log/nginx/liuzheng_access.log jumpserver;

   > error_log /var/log/nginx/liuzheng_error.log;

   > proxy_connect_timeout 300;

   > proxy_read_timeout 300;

   > proxy_send_timeout 300;

   > proxy_buffer_size 64k;

   > proxy_buffers 4 32k;

   > proxy_busy_buffers_size 64k;

   > proxy_temp_file_write_size 64k;


   > ssl on;

   > ssl_certificate /xxxxx.crt;

   > ssl_certificate_key /xxxxx.key;

   > ssl_client_certificate /xxxxx.crt;

   > ssl_session_timeout 5m;

   > ssl_verify_client on;

   > ssl_protocols  SSLv2 SSLv3 TLSv1;

   > ssl_ciphers ALL:!ADH:!EXPORT56:RC4+RSA:+HIGH:+MEDIUM:+LOW:+SSLv2:+EXP;

   > ssl_prefer_server_ciphers   on;

   > location = /favicon.ico {

   >log_not_found off;

   > }

   > location ^~ /ws/ {

   >    proxy_pass http://localhost:3000/ws/;

   >    proxy_set_header X-Real-IP $remote_addr;

   >    proxy_set_header Host $host;

   >    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

   >    # WebSocket support (nginx 1.4)

   >    proxy_http_version 1.1;

   >    proxy_set_header Upgrade $http_upgrade;

   >    proxy_set_header Connection "upgrade";

   >    }

   >    location / {

   >    root html;

   >    index index.html index.htm;

   >    proxy_set_header Host $host;

   >    proxy_set_header X-Real-IP $remote_addr;

   >    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

   >    proxy_set_header X-Forwarded-Proto $https;

   >    proxy_pass http://127.0.0.1:3000;

   >    }

   >    }

   >    server {

   >    listen 80;

   >    server_name xxxxxxxxx;

   >    charset utf-8;

   >    rewrite ^/(.*) https://xxxxxxxxx/$1 permanent;

   >    }

* 需要修改 jumpserver.conf 配置文件中的websocket_url 部分 ws改成wss

   > [base]

   > url = http://192.168.20.151

   > websocket_url = wss://192.168.20.151

   > key = 3gh1wukrxq235tab

   > ip = 127.0.0.1

   > port = 3000

   > log = debug

   > ...

   > ...