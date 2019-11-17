# pre 20191117 - needs documentation

# 20191117 - fix run blockchain at startup not working
  
setup pm2 to restart after boot  
pm2 start --name blockchain /home/lisk/lisk.bike/blockchain/index.js  
pm2 save  
pm2 startup  
-> execute generated commandline  
reboot & test  

