# Notes sur l'archivage automatique de la plateforme

## Sommaire

 - [SFTP](#SFTP)
 - [Script local de sauvegarde](#Script-local-de-sauvegarde)
 - [automatisation des sauvegardes en local - CRON](#automatisation-des-sauvegardes-en-local---CRON)

### SFTP

 - l'option a été activé dans OVH Manager
 - il suffit de se connecter en sftp au lieu de ftp pour accéder aux fichiers du site.
 - _il n'est pas nécessaire de se connecter en SFTP pour la suite ci-dessous_

### Script local de sauvegarde

**ATTENTION : ce script ne fonctionne que si votre NomWiki est correctement autorisé dans wakka.config.php**

 - sur votre ordinateur en Linux, créer le fichier suivant `saveCdlT.sh` en mettant à jour `<YOUR_USER_NAME>` et `<YOUR_PWD_IN_md5>`
```
#!/bin/bash
file_name="cdlt_palteforme"
dateTime=`date +%FT%H-%M-%S`
currentFileNamePre="archive/"$file_name"_"
currentFileNamePost="_"$dateTime".zip"
mkdir -p archive
url="https://lescheminsdelatransition.org/plateforme/?GererSite"
# label: name
user_name="<YOUR_USER_NAME>"
# label: password and password_confirm_md5
pwd_md5="<YOUR_PWD_IN_md5>"
mode="pages"
currentFileName=$currentFileNamePre$mode$currentFileNamePost
curl $url --cookie "name=$user_name;password=$pwd_md5"  -o $currentFileName -d "password_confirm_md5=$pwd_md5" -d "export=$mode" --silent
mode="forms"
currentFileName=$currentFileNamePre$mode$currentFileNamePost
curl $url --cookie "name=$user_name;password=$pwd_md5"  -o $currentFileName -d "password_confirm_md5=$pwd_md5" -d "export=$mode" --silent
mode="entries"
currentFileName=$currentFileNamePre$mode$currentFileNamePost
curl $url --cookie "name=$user_name;password=$pwd_md5"  -o $currentFileName -d "password_confirm_md5=$pwd_md5" -d "export=$mode" --silent
mode="sql"
currentFileName=$currentFileNamePre$mode$currentFileNamePost
curl $url --cookie "name=$user_name;password=$pwd_md5"  -o $currentFileName -d "password_confirm_md5=$pwd_md5" -d "export=$mode" --silent
```

### automatisation des sauvegardes en local - CRON

sur votre ordinateur Linux, en ligne de commande taper
```

#!/bin/bash
# full path to folder
folder="/cdlt_plateforme/"
fileName="dump_wiki.sh"
tmpfilename="crontabTmpFile.txt"
outputfilename="outputAutoSaveDump.log"
logfilename="logAutoSaveDump.log"
crontab -l > $tmpfilename
# all days at 8:03am
echo '3 8 * * *'" cd $folder && $folder$fileName > $outputfilename 2> $logfilename" >> $tmpfilename
# import new option
crontab $tmpfilename
rm $tmpfilename

```