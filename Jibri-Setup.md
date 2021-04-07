### AWS S3 Bucket
 

### Dropbox

apt-get install jq 
apt install unzip
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
./aws/install      
Modify /etc/jitsi/jibri/jibri.conf

finalize-script = "/usr/local/bin/jitsi_uploader.sh"
These files need to be in /var/lib/lxc/eb-jibri-template/rootfs/usr/local/bin

https://github.com/jpkelly/emrah-buster-templates/tree/master/machines/eb-jibri-template/usr/local/bin