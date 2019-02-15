====== 實驗室網頁 ======

host ''pl.csie.ntut.edu.tw''

===== https 設定 =====

依據 [[https://cnc.ntut.edu.tw/files/14-1008-75713,r179-1.php?Lang=zh-tw|計網中心的建議]]，使用免費憑證 [[https://letsencrypt.org/|Let's Encrypt]]。

參考 [[https://certbot.eff.org/lets-encrypt/ubuntuother-apache|Certbot]] 完成以下動作:

完成後憑證儲存於: /etc/letsencrypt/live/pl.csie.ntut.edu.tw/fullchain.pem \\
private key 儲存於: /etc/letsencrypt/live/pl.csie.ntut.edu.tw/privkey.pem

==== 注意 ====

由於學校已經封鎖 http 連線，因此在產生有效的 ssl 憑證之前我們需要先產生一組自簽署的 ssl 憑證讓 https 連線可以通；並將 http 連線 redirect 至 https。接著我們才可以透過 certbot 來連線產生有效的憑證。

生成自簽署憑證指令：
<code>
$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/selfsigned.key -out /etc/ssl/certs/selfsigned.crt
</code>

==== Apache Server 設定 ====
<code>
$ wget https://dl.eff.org/certbot-auto
...
$ chmod a+x certbot-auto
...
$ sudo ./certbot-auto --apache
...
Enter email address (used for urgent renewal and security notices) (Enter 'c' to
cancel):ntutsoftsyslab@gmail.com

-------------------------------------------------------------------------------
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
agree in order to register with the ACME server at
https://acme-v01.api.letsencrypt.org/directory
-------------------------------------------------------------------------------
(A)gree/(C)ancel:A

-------------------------------------------------------------------------------
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let's Encrypt project and the non-profit
organization that develops Certbot? We'd like to send you email about EFF and
our work to encrypt the web, protect its users and defend digital rights.
-------------------------------------------------------------------------------
(Y)es/(N)o: N

Which names would you like to activate HTTPS for?
-------------------------------------------------------------------------------
1: pl.csie.ntut.edu.tw
2: scrum.tw
3: www.scrum.tw
-------------------------------------------------------------------------------
Select the appropriate numbers separated by commas and/or spaces, or leave input
blank to select all options shown (Enter 'c' to cancel):1
Obtaining a new certificate
Performing the following challenges:
http-01 challenge for pl.csie.ntut.edu.tw
Waiting for verification...
Cleaning up challenges
Created an SSL vhost at /etc/apache2/sites-available/default-le-ssl.conf
Enabled Apache ssl module
Deploying Certificate to VirtualHost /etc/apache2/sites-available/default-le-ssl.conf
Enabling available site: /etc/apache2/sites-available/default-le-ssl.conf

Please choose whether or not to redirect HTTP traffic to HTTPS, removing HTTP access.
-------------------------------------------------------------------------------
1: No redirect - Make no further changes to the webserver configuration.
2: Redirect - Make all requests redirect to secure HTTPS access. Choose this for
new sites, or if you're confident your site works on HTTPS. You can undo this
change by editing your web server's configuration.
-------------------------------------------------------------------------------
Select the appropriate number [1-2] then [enter] (press 'c' to cancel):1

-------------------------------------------------------------------------------
Congratulations! You have successfully enabled https://pl.csie.ntut.edu.tw

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=pl.csie.ntut.edu.tw
-------------------------------------------------------------------------------

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/pl.csie.ntut.edu.tw/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/pl.csie.ntut.edu.tw/privkey.pem
   Your cert will expire on 2018-07-12. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot-auto
   again with the "certonly" option. To non-interactively renew *all*
   of your certificates, run "certbot-auto renew"
 - Your account credentials have been saved in your Certbot
   configuration directory at /etc/letsencrypt. You should make a
   secure backup of this folder now. This configuration directory will
   also contain certificates and private keys obtained by Certbot so
   making regular backups of this folder is ideal.
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le

</code>

連結至: https://www.ssllabs.com/ssltest/analyze.html?d=pl.csie.ntut.edu.tw

重新啟動 apache2: ''$ sudo service apache2 restart''

啟動後，應可以連結至: https://pl.csie.ntut.edu.tw


==== Nginx Server 設定 ====
以 Ubuntu 16.04 server 為例：

=== 0. 生成自簽署憑證，並調整 /etc/nginx/nginx.conf：===

由於學校已經封鎖 http 連線，因此在產生有效的 ssl 憑證之前我們需要先產生一組自簽署的 ssl 憑證讓 https 連線可以通；並將 http 連線 redirect 至 https。接著我們才可以透過 certbot 來連線產生有效的憑證。

請輸入以下指令：
<code>
$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/selfsigned.key -out /etc/ssl/certs/selfsigned.crt
$ sudo mkdir -p /var/www/.well-known/acme-challenge/
</code>
nginx.conf：
<code>
server {
    listen        80;
    server_name   {{ YOUR DNS }};
    return 301 https://$host$request_uri;
}

server {
    listen        443 ssl;
    server_name   {{ YOUR DNS }};
    ssl_certificate   /etc/ssl/certs/selfsigned.crt;
    ssl_certificate_key    /etc/ssl/private/selfsigned.key;
    location / {
        proxy_pass http://{{ YOUR DNS }}:{{ YOUR PORT }};    # To the port of your service. 
    }
    
    # Certbot needs /.well-known/acme-challenge/{KEY} to check dns. 
    location /.well-known {
        root /var/www;
    }
}
</code>
設定完成後執行：
<code>
$ sudo nginx -s reload
</code>

可以 root 身份（不能用 sudo）執行以下指令確認設定是否正確：
<code>
$ echo -n "Testing acme-challenge" >  /var/www/.well-known/acme-challenge/test
$ curl -ikL http://{{ YOUR DNS }}/.well-known/acme-challenge/test
</code>

如果執行結果如下，則設定正確；否則設定錯誤。
<code>
HTTP/1.1 301 Moved Permanently
Server: nginx/1.10.3 (Ubuntu)
Date: Thu, 20 Dec 2018 12:52:02 GMT
Content-Type: text/html
Content-Length: 194
Connection: keep-alive
Location: https://ssl-geometra-ci.csie.ntut.edu.tw/.well-known/acme-challenge/test

HTTP/1.1 200 OK
Server: nginx/1.10.3 (Ubuntu)
Date: Thu, 20 Dec 2018 12:52:02 GMT
Content-Type: application/octet-stream
Content-Length: 22
Last-Modified: Thu, 20 Dec 2018 09:21:42 GMT
Connection: keep-alive
ETag: "5c1b5f26-16"
Accept-Ranges: bytes

Testing acme-challenge
</code>

=== 1. 安裝 certbot： ===
<code>
$ sudo apt-get update
$ sudo apt-get install software-properties-common
$ sudo add-apt-repository universe
$ sudo add-apt-repository ppa:certbot/certbot
$ sudo apt-get update
$ sudo apt-get install certbot
</code>
=== 2. 執行 certbot： ===
<code>
$ sudo certbot certonly

...

How would you like to authenticate with the ACME CA?
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
1: Spin up a temporary webserver (standalone)
2: Place files in webroot directory (webroot)
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Select the appropriate number [1-2] then [enter] (press 'c' to cancel): 2

Plugins selected: Authenticator webroot, Installer None
Enter email address (used for urgent renewal and security notices) (Enter 'c' to cancel): {{ YOUR EMAIL }}

Starting new HTTPS connection (1): acme-v02.api.letsencrypt.org

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Please read the Terms of Service at
https://letsencrypt.org/documents/LE-SA-v1.2-November-15-2017.pdf. You must
agree in order to register with the ACME server at
https://acme-v02.api.letsencrypt.org/directory
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(A)gree/(C)ancel: A

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Would you be willing to share your email address with the Electronic Frontier
Foundation, a founding partner of the Let's Encrypt project and the non-profit
organization that develops Certbot? We'd like to send you email about our work
encrypting the web, EFF news, campaigns, and ways to support digital freedom.
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
(Y)es/(N)o: Y

Starting new HTTPS connection (1): supporters.eff.org
Please enter in your domain name(s) (comma and/or space separated)  (Enter 'c'
to cancel):{{ YOUR DNS }}

Obtaining a new certificate
Performing the following challenges:
http-01 challenge for {{ YOURT DNS }}
Input the webroot for {{ YOURT DNS }}: (Enter 'c' to cancel): /var/www
</code>
=== 3. 設定 /etc/nginx/nginx.conf 如下： ===
<code>
server {
    listen        80;
    server_name   ssl-geometra-ci.csie.ntut.edu.tw;
    return 301 https://$host$request_uri;
}

server {
    listen        443 ssl;
    server_name   ssl-geometra-ci.csie.ntut.edu.tw;
    ssl_certificate   /etc/letsencrypt/live/{{ YOUR DNS }}/fullchain.pem;
    ssl_certificate_key    /etc/letsencrypt/live/{{ YOUR DNS }}/privkey.pem;
    location / {
        proxy_pass http://ssl-geometra-ci.csie.ntut.edu.tw:8080;
    }
    location /.well-known {
        root /var/www;
    }
}
</code>
設定完成後執行：
<code>
$ sudo nginx -s reload
</code>
=== 4. 已完成 https 設定。 ===

===== 自動更新憑證 =====

<code>
$ sudo certbot renew --dry-run
</code>

letsencryp所提供的憑證只有90天的期限，這個指令可以在憑證過期前自動更新憑證

===== 更新憑證 =====

<code>
$ cd /home/teddy12090
$ sudo ./certbot-auto --apache certonly
</code>

如果不能更新，可能是 dns server 沒設定好 (無法從發行憑證的網址找到其對應的 IP 位址)，可以參考[[http://note.drx.tw/2008/02/ubuntu-dns.html|這網站的內容]]解決。




==== Gitlab SSL 設定 ==== 
=== 1.安裝Certbot 套件==== 
<code>
$ sudo add-apt-repository ppa:certbot/certbot 
$ sudo apt-get update
$ sudo apt-get install certbot              // install Certbot with apt-get
</code>

=== 2.準備配置Web root 驗證 ===  
準備憑證放置位置與設定gitlab組態
<code>
$ sudo mkdir -p /var/www/letsencrypt        // To set up web root domain validation for GitLab, our first step will be to create a dummy document root
$ sudo nano /etc/gitlab/gitlab.rb          // adjust GitLab's Nginx configuration to use this 
</code>

^  /etc/gitlab/gitlab.rb  ^
|<code>
. . .
nginx['custom_gitlab_server_config'] = "location ^~ /.well-known { root /var/www/letsencrypt; }"
. . . </code>|

重啟組態，讓剛剛設定生效
<code>
$ sudo gitlab-ctl reconfigure                // apply the changes to GitLab's Nginx configuration by reconfiguring the application again
</code>

=== 2.生成自簽署憑證讓Certbot的認證可以通過 ===
因為學校已經封鎖 http 連線，因此在產生有效的 ssl 憑證之前我們需要先產生一組自簽署的 ssl 憑證讓 https 連線可以通過，這樣Certbot的認證也才可以通過。

產生自簽署憑證與設定gitlab組態
<code>
$ sudo mkdir -p /etc/gitlab/ssl
$ sudo chmod 700 /etc/gitlab/ssl
$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/gitlab/ssl/selfsigned.key -out /etc/gitlab/ssl/selfsigned.crt
$ sudo nano /etc/gitlab/gitlab.rb
</code>
^  /etc/gitlab/gitlab.rb  ^
|<code>
. . .
external_url 'https://your_domain'
. . .
nginx['redirect_http_to_https'] = true
. . .
nginx['ssl_certificate'] = "/etc/gitlab/ssl/selfsigned.crt"
nginx['ssl_certificate_key'] = "/etc/gitlab/ssl/selfsigned.key"
</code>|

=== 3.讓Certbot產生憑證並配置憑證 ===
產生SSL憑證與配置gitlab組態
<code>
$ sudo certbot certonly --webroot --webroot-path=/var/www/letsencrypt -d your_domain
$ sudo ls /etc/letsencrypt/live/your_domain         // check the folder contains fullchain.pem and privkey.pem
$ sudo nano /etc/gitlab/gitlab.rb
</code>
^  /etc/gitlab/gitlab.rb  ^
|<code>
. . .
nginx['ssl_certificate'] = "/etc/letsencrypt/live/your_domain/fullchain.pem"
nginx['ssl_certificate_key'] = "/etc/letsencrypt/live/your_domain/privkey.pem"
. . .
</code>|

設定防火牆
<code>
$ sudo ufw allow https
$ sudo ufw allow http
$ sudo ufw status  //check 443 and 80 are allow
</code>
重啟組態，讓設定生效
<code>
$ sudo gitlab-ctl reconfigure
</code>

=== 4.驗證Certbot重新產生憑證功能 ===
驗證certbot renew 功能是否可以正常使用
<code>
$ sudo certbot renew --dry-run   // If you see no errors, you're all set.
</code>

=== 5.定期更新憑證 ===
撰寫排程來在定期更新憑證
<code>
$ crontab -e
</code>

^  /crontab  ^
|<code>
. . .
# m h dom mon dow   command
30 2  *  *   *     certbot renew
</code>|
