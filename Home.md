# Jitsi Install Steps 

### Emrah has an installer here which does not use containers. (Installs both Jitsi and Jibri)
https://github.com/emrahcom/emrah-tools/tree/main/jitsi/installer/jibri

Will not install on smaller than 2xlarge instance unless script memory limit is adjusted.

#### Instructions
Web server FQDN, and TURN server FQDN must have DNS entries to point to IP address of the AWS instance.
```
sudo -i

wget -O jitsi-jibri-installer https://raw.githubusercontent.com/emrahcom/emrah-tools/main/jitsi/installer/jibri/jitsi-jibri-installer

export JITSI_HOST=jitsi.yourdomain.com
export TURN_HOST=turn.yourdomain.com

bash jitsi-jibri-installer
```
https://community.jitsi.org/t/tutorial-how-to-install-the-new-jibri/88861

https://github.com/switnet-ltd/quick-jibri-installer

https://github.com/emrahcom/emrah-tools/tree/main/jitsi/installer

$ENABLE_GRAFANA_DSH" = "yes" 