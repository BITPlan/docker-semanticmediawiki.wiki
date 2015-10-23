Welcome to the docker-semanticmediawiki wiki!
# FAQ
## How do I reset the Sysop password?
https://www.mediawiki.org/wiki/Manual:Resetting_passwords shows how to do it
e.g. attach to your container e.g. with the run script or by
docker exec -it smw /bin/bash
```
php /var/www/html/mediawiki/maintenance/changePassword.php --user=Sysop --password=new password
```