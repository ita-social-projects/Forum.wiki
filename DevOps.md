## Run progect localy in linux
-create file in linux. *.sh
-give file run rules.

``` cmand
chmod +x forum.sh
```

absolute path  
```comand
pwd 
```

file content
``` comand
#!/bin/bash
export PORT=8080
gnome-terminal -- python /home/AbsolutePath/Forum/manage.py runserver
sleep 5
gnome-terminal -- /bin/bash -c 'cd /home/AbsolutePath/Forum/FrontEnd && npm restart; exec bash'
```