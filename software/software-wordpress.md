# Links
- http://nginxlibrary.com/wordpress-permalinks/
- https://code.tutsplus.com/tutorials/apache-vs-nginx-pros-cons-for-wordpress--cms-28540
- https://codex.wordpress.org/Nginx
- https://codex.wordpress.org/Using_Permalinks                                                                     
- https://github.com/pothi/wordpress-nginx
- https://www.nginx.com/blog/9-tips-for-improving-wordpress-performance-with-nginx/
- https://www.redsandmarketing.com/blog/nginx-servers-wordpress-dont-mix/
- https://www.smashingmagazine.com/2016/05/modern-wordpress-server-stack/

# Nginx configuration for wordpress
## Core
```
location / {
  index index.php index.html index.htm;
  # Last target of try_files directive is required for permalinks
  try_files $uri $uri/ /index.php?$args;
}

location ~ /\. {
  deny all;
}

location ~* ^/wp-content/uploads/.*.(html|htm|shtml|php|js|swf)$ {
    deny all;
}

location ~* wp-config.php {
    deny all;
}
```

## Configuration for akismet plugin
```
location ~ \.php$ {
  fastcgi_pass            unix:/run/php/php7.0-fpm.sock;
  try_files               $uri =404;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  fastcgi_index           index.php;
  fastcgi_read_timeout    300;
  include                 fastcgi.conf;
}
```

## Wordpress plugins
Some wordpress plugins include an .htaccess file. As nginx does not support those, the .htaccess has to be translated and incorporated in the main nginx configuration file.

# Permissions
## Links
- https://bjornjohansen.no/strict-file-ownership-for-wordpress
- https://codex.wordpress.org/Changing_File_Permissions
- https://codex.wordpress.org/Configuring_Automatic_Background_Updates
- https://codex.wordpress.org/Hardening_WordPress
- https://codex.wordpress.org/Updating_WordPress
- https://gist.github.com/Adirael/3383404
- https://stackoverflow.com/questions/18352682/correct-file-permissions-for-wordpress
- https://www.wordfence.com/learn/how-to-harden-wordpress-sites/

## Super laxed permissions
All files in the webroot are owned by the user running the webserver (www-user), or the php interpreter if using php-fpm:
```
chown -R www-user:www-user /path/to/webroot/
find /path/to/webroot -type f -exec chmod 0644 {} \;
find /path/to/webroot -type d -exec chmod 0755 {} \;
chmod 0600 /path/to/webroot/wp-config.php
```


## Laxed permissions
Files are owned by user. User running the webserver (www-user) has only read access to the webroot except for the wp-content folder:
```
chown -R user:user /path/to/webroot/
chown -R user:www-user /path/to/webroot/wp-content/
find /path/to/webroot -type f -exec chmod 0644 {} \;
find /path/to/webroot -type d -exec chmod 0755 {} \;
find /path/to/webroot/wp-content -type f -exec chmod 0664 {} \;
find /path/to/webroot/wp-content -type d -exec chmod 0775 {} \;
chmod 0600 /path/to/webroot/wp-config.php
```

**note:** as the webserver does not have full read/write access, wordpress core auto-update as well as wordpress core update via the web admin interface won't work. Update wordpress core via wp-cli.

**note:** wordpress won't be able to create/update .htaccess files (required when changing the permalink configuration)

## Strict permissions
Files are owned by user. User running the webserver (www-user) has only read access to the webroot except for the wp-content/uploads folder:
```
chown -R user:user /path/to/webroot/
chown -R www-user:www-user /path/to/webroot/wp-content/uploads
find /path/to/webroot -not -perm 0644 -type f -exec chmod 0644 {} \;
find /path/to/webroot -not -perm 0755 -type d -exec chmod 0755 {} \;
chmod 0600 /path/to/webroot/wp-config.php
```

**notes:** all updates (core/plugins/themes) have to be done via wp-cli, themes cannot be edited from the web interface.
