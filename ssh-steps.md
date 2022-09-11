ssh-keygen -t rsa
cd .ssh
cat id_rsa.pub

sudo -u ambari -i
sudo -i


mkdir ~/.ssh
touch ~/.ssh/authorized_keys

echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC0e+WLjT+2j4OcXWuHHqMsQeMvCrK4hrJ0IFpDAgDwfmgxeqgIa4ct50pT9QO10eC6M37eEWrnF3UjR29CqPLr6QQ38yxN+2YEsvR2ckxhOvY6bJMxBw6+LGFlcCecfx6ADaCBcWYM5HZo94o5lpn5tNSoBxUeCc6HTMD4VZROm06YtbHGoB41SHSw5MT9LOEApcLW3C+gXQy7lP/lp224hECHrbWb+cCdlwTbHiADN0eysHNJ7YHTHV9KWhgmIU9uP5hZXG5bx9QcBzLYouGkwwv5sQURLXOo5yzvaQsKj0rqg9Nqi59zeZ7IjvJvBu7Qaq027WgymxkDMScD86E3 root@jp3sitjpmapp03.novalocal" >> ~/.ssh/authorized_keys

chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

sed -i 's/PermitRootLogin no/PermitRootLogin yes/g' /etc/ssh/sshd_config
service sshd restart
