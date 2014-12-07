**MAMP Pro vhosts Setup**

Give yourself a nice URL to connect to your local site, so do the following:

a) Edit the following httpd.conf file to allow virtual hosts:

Macintosh HD ▸ Applications ▸ MAMP ▸ conf ▸ apache ▸ httpd.conf

Around line 570, uncomment the following line:

```# Virtual hosts
#Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf```

To:

```# Virtual hosts
Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf```

b) Add a new virtual host in the httpd-vhosts.conf file:

Macintosh HD ▸ Applications ▸ MAMP ▸ conf ▸ apache ▸ extra ▸ httpd-vhosts.conf

Add the following:

```NameVirtualHost *:80

<VirtualHost *:80>
   DocumentRoot "/Applications/MAMP/htdocs/your-site-name/httpdocs"
   ServerName local.your-site-name.dev
</VirtualHost>```

c) Your Mac’s hosts file

_**Note:**_
This is only applicable to MAMP Pro (I think) - it may be different in MAMP & WAMP.

You do not have to find & edit your Mac’s hosts file - instead, do the following:

In MAMP Pro, you will see a tab called ‘Hosts’. Click this tab & do the following:

---> Click the + to add a new host
---> Give the new host a ‘Server Name’ - in this example, let’s just call it:
     local.your-site-name.dev (the same as we did in the httpd-vhosts.conf file)
---> Browse to the document root and select the correct folder


**Restart Apache**
Then you can browse the site at http://local.your-site-name.dev