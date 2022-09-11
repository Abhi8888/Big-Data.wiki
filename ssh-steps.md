ssh-keygen -t rsa
cd .ssh
cat id_rsa.pub

sudo -u ambari -i
sudo -i


mkdir ~/.ssh
touch ~/.ssh/authorized_keys

echo "<id-rsa.pub key>" >> ~/.ssh/authorized_keys

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

sed -i 's/PermitRootLogin no/PermitRootLogin yes/g' /etc/ssh/sshd_config
service sshd restart
