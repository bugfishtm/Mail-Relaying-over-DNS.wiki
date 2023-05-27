General Informations

Here you can see general informations about this software, you should check them urgently before you use it! I hope you will get an understanding what this software is for and how you can use it. If you have questions outside this documentations do not hesitate to contact me! This software will occupy the email functionality of the server it is installed on, keep this in mind - this script will break a running mail configuration and change it for its purpose! It can not be used with plesk or other software which does manage mail configurations side-by-side. It is clearly advised, to install this sofware on a dedicated server for it!
About this Software

This websoftware makes your server to a mail backup relay! It can be used standalone, by users configuring domains which should be relay to master-mail-servers - besides that this panel can be used on a secondary dns server and fetch to registered dns domains. More informations below. To summarize, if you have a mail server which is receiving and sending mails this server will be untouched. But if you plan to have a second server as backup, so if your master-mail server goes offline and you want to store incoming mail on a secondary mail server until the master server is online again. The mail will then be forwarded to the "real" server. You can set up the related Master-Mail Server per domain and you can set up different Relay Servers, which than can be connected to Mail Domains.
Automation with Slave DNS

If you have a secondary DNS Server already running in your infrastructure, you can use this as purpose. In this case you already have a server which contains domain informations, for domains which should maybe be relayed on this secondary dns server. You can use this websoftware on your secondary DNS Server. If you set up your settings.php with fitting configuration, if will automatically fetch the local domains from the Bind9 files and save them into database. The script will determine a relay server (you can change determination settings in settings.php) and then rewrite postfix configuration (automatically) with the cronjob, set up in the installation, so that the secondary dns domains will all be auto-registered into the webinterface. So you do not have to do anything like configure domains or anything. You can still intervene if you determined settings for a domain if wrong and change it like you need it.
DNS Entry for 2nd Server

If you have now a master mail server and this software running on another server, you need to edit your dns records for the incoming mail domain. You need to add a second MX Entrie with lower priority, the hostname shall be the mail hostname of your secondary mail backup server (where this software is running on). In this case, if a mail is sended to this domain and your first server is not available, the mail will than be delivered to your 2ndary server and be in a waiting list and delivered in time when the master server is back online again. The mail will then be forwarded to the server, which has been set up as relay in the webinterface.
User Management

This webinterface comes with simple user management and permission system...
Urgent Information

Do never use this software in a running mail environment! It will break the mail configuration and function if you change configuration on a running plesk or other mail system! Only use on a dedicated server for this purpose (or maybe a secondary dns server). It is advised that you have some experience in mail administration if you use this script.
Installation

Please read this documentation and the part above carefully, before you install this software...
Requirements

    Server with Static IP Recommended + Root Access
    Apache2 with PHP7.4/8.0/8.1
    Apache2 Modules Rewrite/Header/SSL (Recommended)
    PHP Modules: curl, intl, gd
    Postfix installed (see below for configuration)
    Open Firewall Ports for Mail (25, 465, 587) and the Webinterface (80/443 default)
    Access to MySQL Database

Installation Steps

    Download this Repository
    Upload all Files out of the source directory to your webservers websites root directory...
    Check settings.sample.php and set up as needed, look at the comments to find out what the differents settings do or take a look below. After you have edited the file with the needed informations, rename it to settings.php. At list of Variables and what they mean can be seen below.
    You do not need to install any sql tables, they will be installed automatically...
    Setup Postfix Configuration (/etc/postix/main.cf) as described below.
    Setup Cronjob as described below.

Postfix Setup

Do not use this configuration in a running Mail Environment!
smtpd_banner = $myhostname ESMTP $mail_name (Debian/GNU)
biff = no
append_dot_mydomain = no
readme_directory = no
compatibility_level = 2

smtpd_tls_cert_file=*****PATHTOSSLCERT*****
smtpd_tls_key_file=*****PATHTOSSLKEY*****
smtpd_use_tls=yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated reject_unauth_destination
myhostname = *****THISMAILSRVHOSTNAME*****
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
myorigin = /etc/mailname
mydestination = $myhostname, localhost
relayhost =
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = all
maximal_queue_lifetime = 30d

relay_recipient_maps =
relay_domains = hash:/etc/postfix/relaydomains
transport_maps = hash:/etc/postfix/transportmaps

Cronjobs

To make this software function you need to setup 2 cronjobs:

Run this cronjob Daily to reset IP Blacklist:
php _webroot/_cronjob/daily.php >/dev/null 2>&1;

Run this cronjob as you wish (recommended every 30min) to reload the postfix configuration and renew the transport and relaydomains like they are set up in the interface and fetched automatically (if activated):
php _webroot/_cronjob/sync.php >/dev/null 2>&1;

Settings.php Parameter Informations

Here you can see parameters of the settings.sample.php (settings.php) file which can be adjustest for your needs.
Site Parameters

_TITLE_ - Title for Page to be recognizes in Cronjobs or misc.
_COOKIES_ - Pre-String for Cookies to run multiple Instances

MySQL Parameters (Mandatory)

_SQL_HOST_- MySQL Server Host
_SQL_USER_ - MySQL Server Username
_SQL_PASS_ - MySQL Server Password
_SQL_DB_ - MySQL Server Database

Security Parameters

_IP_BLACKLIST_DAILY_OPLIMIT_ - Login IP Ban Limit for Fails
_CSRF_VALID_LIMITTIME_ - Set Valid Time in Seconds for CSRF

Postfix Parameters

_CRON_RELAYMAP_ - Path to Transport Map.. Default is: /etc/postfix/relaydomains
__CRONTRANSMAP_ - Path to Transport Map.. Default is: /etc/postfix/transportmaps

Auto-Domain Fetch Configuration

If Domains have been fetched automatically, in the settings file you can choose the handle priority with an defined array.
dns-dom : Auto Fetched Domain, which has itself as MX Receiver
dns-txt: Auto Fetched Domain, which has a Relay inside TXT
dns-sub: Auto Fetched Entrie, with subdomain preconfigured in settings.php used.

_CRON_ARRAY_ - Array to Order Priorities for DNS MX Fetch Methods (See Below)
_CRON_MODE_ - 1 = Get Domains from named.conf file
_CRON_MODE_1_PATH_ - Set Path to named.conf file
_CRON_MODE_ - 2 = Get Domains cached File Names in Folder
_CRON_MODE_1_PATH_ - Set Path to Bind Cache Files Folder
_CRON_CLEANUP_ - Delete DNS Domains when Deleted from DNS File on DNS Cronjob Update
DNS MX Fetch Method (CRON ARRAY) "dns-dom"

If Activated, will use domain name as Mail name if nothing else specified in before prioritised methods.
_CRON_DOMAIN_ASRELAY_ - true = Active | false = Inactive
_CRON_DOMAIN_AS_RELAYPORT_ - Port for Domain Relay
_CRON_DOMAIN_AS_RELAYPROT_ - SMTP / SMTPS
DNS MX Fetch Method (CRON ARRAY) "dns-sub"

If Activated, will use domain name with added subdomain as Mail name if nothing else specified in before prioritised methods.
_CRON_SUB_ASRELAY_ - true = Active | false = Inactive
_CRON_SUB_AS_RELAYSUB_ - Subdomain to add before Domain for example "mail" without dot after.
_CRON_SUB_AS_RELAYPORT_ - Port for Domain Relay
_CRON_SUB_AS_RELAYPROT_ - SMTP / SMTPS
DNS MX Fetch Method (CRON ARRAY) "dns-txt"

If Activated, will use domain txt entrie with defined entrie name to get relay id and use this relay, see txt entrie which are possible in a created relay at "DNS" details..
_CRON_TXT_TORELAY_ - true = Active | false = Inactive
_CRON_TXT_TO_RELAYSTRING_ - TXT Entrie Descriptor which will be used to find the relay id
Default Login for Webinterface

Username: admin
Passwort: changeme
Issues

If you encounter issues or have questions using this software, do not hesitate write us at our Forum on [www.bugfish.eu/forum](https://www.bugfish.eu/forum)!
Interesting URLs

There may is a tutorial video available on my youtube channel [here](https://www.youtube.com/channel/UC3cOjFu-MLj8GGDkpeIhqhQ). The playlist w[here](https://www.youtube.com/playlist?list=PL6npOHuBGrpBw4hKaalqa1E8tGNNf8KoO) i store this kind of videos is here.

    You can find the Documentation here:
    https://bugfishtm.github.io/Mail-Relaying-over-DNS/

    You can find the Github Repository here:
    https://github.com/bugfishtm/Mail-Relaying-over-DNS

    Visit my website on:
    https://bugfish.eu

    In case my website is offline see:
    https://bugfish-fs.000webhostapp.com/

    This is my Blogspot website:
    https://bugfishtm.blogspot.com/

    My Personal Github Page with my Projects:
    https://bugfishtm.github.io/

License
Copyright 2023 Jan-Maurice Dahlmanns (Bugfish)
MIT LICENSE

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.