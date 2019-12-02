# pre 20191117 - needs documentation

# 20191117 - fix run blockchain at startup not working
  
setup pm2 to restart after boot  
pm2 start --name blockchain /home/lisk/lisk.bike/blockchain/index.js  
pm2 save  
pm2 startup  
-> execute generated commandline  
reboot & test  

# 20191202 - demo LCU
(used V3 image to create new node "apollo.lisk.bike")  
- git pull not working because of locally modified files  

Add the following to your ssh config to enable auto login lisk user and ratom  
``` 
Host apollo.lisk.bike hades.lisk.bike  
  RemoteForward 52698 localhost:52698  
  ServerAliveInterval 240  
  user lisk  
```



