1. Create a script.sh file

`touch script.sh`

2. Change permission and make the file executable

`chmod +x script.sh`

3. Edit the file

`nano script.sh`

4. Add the commands

```
#!/bin/sh
cd /var/www/hosts/ippeistagingsite.com/httpdocs
git checkout staging
git pull
```

5. Save and exit

`ctrl + 0`

`ctrl + x`
