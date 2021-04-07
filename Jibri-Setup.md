### Jibri
    
Modify `/etc/jitsi/jibri/jibri.conf`
```
finalize-script = "/usr/local/bin/jitsi_uploader.sh"
```

Add scripts for processing files
```
sudo -i
cd /usr/local/bin
wget https://raw.githubusercontent.com/jpkelly/emrah-buster-templates/master/machines/eb-jibri-template/usr/local/bin/dropbox_uploader.sh
wget https://raw.githubusercontent.com/jpkelly/emrah-buster-templates/master/machines/eb-jibri-template/usr/local/bin/jitsi-recording-service.sh
wget https://raw.githubusercontent.com/jpkelly/emrah-buster-templates/master/machines/eb-jibri-template/usr/local/bin/jitsi_uploader.sh
chmod +x dropbox_uploader.sh
chmod +x jitsi-recording-service.sh
chmod +x jitsi_uploader.sh
```
Note jitsi-recording-service.sh needs AWS credentials added

### Dropbox
https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-web-integrations



### AWS S3 Bucket - 
 

```
apt-get install jq 
apt install unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
./aws/install  
```


The following files need to be in /usr/local/bin (?)
https://github.com/jpkelly/emrah-buster-templates/tree/master/machines/eb-jibri-template/usr/local/bin