Welcome to the nginx-f5.com wiki!
编译安装nginx 1.14.2

`sudo wget -P /etc/yum.repos.d https://cs.nginx.com/static/files/nginx-plus-7.4.repo`

`sudo mkdir /home/geek/nginx/`

`cd /home/geek/nginx/`

`wget http://nginx.org/download/nginx-1.14.2.tar.gz`

`tar -xzf nginx-1.14.2.tar.gz `

`cd nginx-1.14.2`

`whereis vim`

`cp -r contrib/vim/* /usr/share/vim/vimfiles/` /*将nginx的vim附加到本机*/
注：：如果本机没有vim，可以使用yum install vim -y命令安装。

有必要对make编译环境更新
`yum -y install gcc gcc-c++ autoconf automake make`

`yum -y install pcre-devel`

`yum install -y zlib-devel`


创建个nginx目录，后面用作编译后的存放目录
`cd /home/geek/`

`mkdir nginx`


开始编译
`cd /home/geek/nginx-1.14.2`

`./configure --prefix=/home/geek/nginx/`

`make`

`make install`


启动nginx
`cd /home/geek/nginx/sbin/`

`./nginx`

`vim nginx.conf`

[root@localhost conf]# vim nginx.conf

   ` gzip_comp_level 2;`

    `server {`

        `listen       8080;`

        `server_name  localhost;`

        `#charset koi8-r;`

        `access_log  logs/geek.access.log  main;`

        `location / {`

            `alias  dlib/;`

            `#root   html;`

            `index  hackit.html index.html index.htm index.php;`

        `}`

        `#error_page  404              /404.html;`

        `# redirect server error pages to the static page /50x.html`

        `#`

        `error_page   500 502 503 504  /50x.html;`

        `location = /50x.html {`

            `root   html;`

        `}`

        `# proxy the PHP scripts to Apache listening on 127.0.0.1:80`

        `#`

        `#location ~ \.php$ {`

        `#    proxy_pass   http://127.0.0.1;`

        `#}`

        `# pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000`

        `#`

        `#location ~ \.php$ {`

        `#    root           html;`

        `#    fastcgi_pass   127.0.0.1:9000;`

        `#    fastcgi_index  index.php;`

        `#    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;`

        `#    include        fastcgi_params;`

        `#}`

        `# deny access to .htaccess files, if Apache's document root`

        `# concurs with nginx's one`

        `#`

        `#location ~ /\.ht {`

        `#    deny  all;`

        `#}`

    `}`


    `# another virtual host using mix of IP-, name-, and port-based configuration`

    `#`

    `#server {`

    `#    listen       8000;`

    `#    listen       somename:8080;`

    `#    server_name  somename  alias  another.alias;`

    `#    location / {`

    `#        root   html;`

    `#        index  index.html index.htm;`

    `#    }`

    `#}`


    `# HTTPS server`

    `#`

    `#server {`

    `#    listen       443 ssl;`

    `#    server_name  localhost;`


    `#    ssl_certificate      cert.pem;`

    `#    ssl_certificate_key  cert.key;`


    `#    ssl_session_cache    shared:SSL:1m;`

    `#    ssl_session_timeout  5m;`


    `#    ssl_ciphers  HIGH:!aNULL:!MD5;`

    `#    ssl_prefer_server_ciphers  on;`

    `#    location / {`

    `#        root   html;`

    `#        index  index.html index.htm;`

    `#    }`

    `#}`

`}`

修改配置文件后重启nginx，他需要重新加载 nginx.conf

`./nginx -s reload`

(如果启动有提示配置文件问题的原因，可以尝试 /home/geek/nginx/sbin/nginx -c /home/geek/nginx/conf/nginx.conf命令)

验证是否成功， 浏览器访问 192.168.182.123:8080