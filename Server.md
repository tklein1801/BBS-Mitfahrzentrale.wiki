## Server aufsetzen

## Installieren der benötigten Packete

- `apt-get update`
- `apt upgrade -y`
- `apt install sudo nano curl -y`
- `wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add —`
- `echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list`
- `apt update`
- `apt install apache2 -y`
- `apt install php7.4 php7.4-cli php7.4-curl php7.4-gd php7.4-intl php7.4-json php7.4-mbstring php7.4-mysql php7.4-opcache php7.4-readline php7.4-xml php7.4-xsl php7.4-zip php7.4-bz2 libapache2-mod-php7.4 -y`

## .htaccess erlauben

1. Wechseln zu `/etc/apache2/`
2. Bearbeiten der config mittels `nano apache2.conf`
3. Manuelle Überschreibungen erlauben

```
<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride All (vorher None)
	Require all granted
</Directory>
```

## Apache Rewrite aktivieren

1. Rewrite mittels `sudo a2enmod rewrite` aktivieren
2. Apache2 neu starten durch `systemctl restart apache2` oder `sudo /etc/init.d/apache2 restart`