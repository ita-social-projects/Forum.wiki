## Run progect localy in linux
1.  -create file in linux. forum.sh or your name.sh

2. -give file run rules.

``` cmand
chmod +x forum.sh
```

absolute path  
```comand
pwd 
```

3. file content
``` comand
#!/bin/bash
export PORT=8080
gnome-terminal -- python /home/AbsolutePath/Forum/manage.py runserver
sleep 5
gnome-terminal -- /bin/bash -c 'cd /home/AbsolutePath/Forum/FrontEnd && npm restart; exec bash'
```

**ps. place the file outside the workspace**