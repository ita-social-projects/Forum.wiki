## Run progect localy in linux
1. Create file in linux forum.sh or your name.sh

2. Give file run rules.

``` comand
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
gnome-terminal -- python /home/AbsolutePath/Forum/BackEnd/manage.py runserver 8000
sleep 5
gnome-terminal -- python /home/AbsolutePath/Forum/BackEnd/celery -A forum worker --loglevel=info
sleep 5
gnome-terminal -- /bin/bash -c 'cd /home/AbsolutePath/Forum/FrontEnd && npm restart; exec bash'
```

**ps. Place the file outside the workspace**