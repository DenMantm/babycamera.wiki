to see processes fro root: sudo -u root forever list

pi zero install node:
https://github.com/sdesalas/node-pi-zero

pi install node:
http://thisdavej.com/beginners-guide-to-installing-node-js-on-a-raspberry-pi/

1. Install forever globally

http://www.instructables.com/id/Nodejs-App-As-a-RPI-Service-boot-at-Startup/
http://stackoverflow.com/questions/21542304/start-node-js-app-on-boot/

2. cd /ect/init.d
   sudo nano NewProcessName

Script:

#!/bin/sh
#/etc/init.d/myService
export PATH=$PATH:/usr/local/bin
export NODE_PATH=$NODE_PATH:/usr/local/lib/node_modules

case "$1" in
start)
exec forever --sourceDir=/home/pi/BabyCam/videoServer -p /home/pi/BabyCam/videoServer server.js supersecret 8081 8082 
;;
stop)
exec forever stop --sourceDir=/home/pi/BabyCam/videoServer server.js
;;
*)
echo "Usage: /etc/init.d/videoServer {start|stop}"
exit 1
;;
esac
exit 0


3. sudo chmod 755 NewProcessName
4. update-rc.d NewProcessName defaults
   ( update-rc.d -f  NewProcessName remove )