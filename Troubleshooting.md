**We tend to describe solution of common problems here. Since our software is still very young we don't know much of them, but for the few we do you'll find a solution here. Please feel free to add your solutions to problems you've met yourself. If you have a problem, please look at this page if it's an open [issue]  (https://github.com/kiwiboom/kiwicookie/issues/), if it's not, you can add a new [issue]  (https://github.com/kiwiboom/kiwicookie/issues/new). This page will be in alphabetical order, by the name of the used tool.**

##[Apache] Excluding an URL (for example for RSS)
For some pages you might not want the cookiewarning to appear, this is pretty easy.

*Warning, before excluding a page you want to make sure it doesn't use cookies, analyzing software or anything where a implicit consent is an obligation.*
* Open the .htaccess file on your website
* Paste `RewriteCond %{REQUEST_URI} !^/XYZ` just after `RewriteCond %{HTTP_COOKIE} !kiwicookie=kiwicookieVal [NC]` and replace XYZ with the (internal) path of the URL.*

## [Apache] Installatron 
Since our script blocks browsers from getting to the website before accepting cookies installatron can't install scripts. The is easy to solve.

**Warning, make sure the external IP of your webserver isn't used for web surfing and only for the webserver. Letting an IP trough infringes the Dutch cookie law. As long as this is only a webserver this probably isn't a problem, but when it is used for web surfing you'll have a problem.**
* Determine the external IP adress of your webserver
* Open the .htaccess file of your website
* Paste `RewriteCond %{REMOTE_HOST} !^XYZ\.XYZ\.XYZ\.XYZ [NC]` just before `RewriteCond %{HTTP_COOKIE} !kiwicookie=kiwicookieVal [NC]` and replace the XYZ's with the external IP of your webserver.

## [Apache] No cookiewarning when using Joomla!.
* Open the `.htaccess` of your Joomla! installation
* Behind the `Read this completely if you choose to use this file`-warning , add the following 
```htaccess
RewriteEngine On
# Condition
RewriteCond %{HTTP_COOKIE} !kiwicookie=kiwicookieVal [NC]
# Just display cookie page, php will handle rest
RewriteRule . kiwicookie/cookie.php [L]
```
* If you use Joomla! in a subfolder, change `RewriteRule . kiwicookie/cookie.php [L]` in `RewriteRule . /kiwicookie/cookie.php [L].`