Apache config example:
```
<VirtualHost *:80>
	DocumentRoot "/Users/josi/Dev/obgs/frontend/public"
	ServerName obgs.local
	ErrorLog "/private/var/log/apache2/obgs-error_log"
	CustomLog "/private/var/log/apache2/obgs-access_log" common
	
	ProxyPass /api/ http://localhost:5000/
	ProxyPassReverse /api/ http://localhost:5000/

	<Directory "/Users/josi/Dev/obgs/frontend/public">
		Options +Indexes +MultiViews +FollowSymLinks
	    AllowOverride All
	    Require all granted
	</Directory>
</VirtualHost>
```
We need to enable mod_proxy and restart Apache
```
a2enmod proxy
a2enmod proxy_http
service apache2 restart
```

Nginx config example
```
server {
    listen 80;

    root /srv/obgs/frontend/public;
    index index.html;

    location /api/ {
        proxy_pass http://localhost:5000/;
    }
}
```