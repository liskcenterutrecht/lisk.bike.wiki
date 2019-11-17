# V1 - still needs documentation
# V2 - still needs documentation

# V3 - 20191117 changes to the V2 image

== lisk bike workshop VPS image #3 changes

### fixed wrong pm2 startup rights with (source https://github.com/Unitech/pm2/issues/2348)  
[fixes error message asking for  
  sudo chown lisk:lisk /home/lisk/.pm2/rpc.sock /home/lisk/.pm2/pub.sock after boot  
]  
`pm2 unstartup  
pm2 startup`
# COPY/PASTE the line shown by pm2 startup  
  
### fixed version mismatch between pm2 in memory and on disk  
`npm install -g pm2   `
  
### install meteor so that the app can be run local  
curl https://install.meteor.com/ | sh  
cd lisk-bike/app  
git pull  
meteor npm install  
npm start  
  
### setup meteor app for use  
* start lisk.bike app  
* set mapbox id in system settings  
* set lisk provider url to https://brainz.lisk.bike  
* create new system wallet  
* create new user wallet  
  
### install ratom for editing in atom via ssh  
`curl -o /usr/local/bin/rmate https://raw.githubusercontent.com/aurora/rmate/master/rmate  
sudo curl -o /usr/local/bin/rmate https://raw.githubusercontent.com/aurora/rmate/master/rmate  
sudo chmod +x /usr/local/bin/rmate  
sudo mv /usr/local/bin/rmate /usr/local/bin/ratom  `
  
### change password for VPS image (prevent prev candidates from messing with new VPS-es)   

