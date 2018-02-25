Open your favourite FTP program and navigate to <WHMCS Directory>/modules/servers/

Extract the WHMCS API zip file to your desktop and navigate to modules/servers and upload the sbdShoutcast folder into the above FTP location

In WHMCS navigate to http://<whmcs>/admin

Click on Setup > Products/Services > Servers

Click Add New server and input the following details

Name: <You Choose>
Hostname: <input url without http://> (Example shoutcast.yourdomain.tld)
IP Address: <URL to shoutcast installation /api/> (Example: http://shoutcast.yourdomain.tld/api/) The trailing '/' is important
Assigned IPs: <put your server ip in here>
Server Stat: <URL to shoutcast installation/stats/>

Type: SbdShoutcast
Username: <your SHOUTcast admin username>
Password: <your SHOUTcast admin password>


Setup is now complete, You can now add a product service of type SbdShoutcast.
Each shoutcast product needs the following custom fields:

If you want your users to be able to select how much space they need for the AutoDJ, with in the product options set AutoDJ space to empty, then add this as an configurable option.
The exact name used "AutoDJ Space" must be used.

![](http://client.scottishbordersdesign.co.uk/images/autodj.png)

Then in your product go to Configurable Options and select the one you have just created.