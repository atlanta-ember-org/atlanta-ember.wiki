Uses Digital Ocean Droplet
  * IP: 45.55.144.150
  * access with ssh key (add them through the DO interface)
  * discourse site is at /var/discourse
  * edit settings at /var/discourse/containers/app.yml

If you change the app.yml file you may need to rebuild the app.
```
cd /var/discourse/
./launcher rebuild app
```

Some helpful resources
  * https://github.com/discourse/discourse/blob/master/docs/INSTALL-digital-ocean.md
  * https://meta.discourse.org/t/troubleshooting-email-on-a-new-discourse-install/16326