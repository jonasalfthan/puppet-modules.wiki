1. sudo rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
Since I install puppet as stand-alone: 

2. yum install puppet

3. yum install git (to get the puppet classes)

4. yum install vim

5. change the .ssh/config file to match server where repos shall be updated from.

6. cd /root && git clone <this repo>

7. cd /etc/puppet/ && rm modules -r && ln /root/puppetmodules/ modules -s

7.5 puppet module install puppetlabs-postgresql

8. puppet apply /etc/puppet/modules/anttiprojecttrigger/manifests/init.pp

9. setup some manual stuff: like passwords for users and allow password authentication

10. install maven. not in a yum repo

sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven
mvn --version
11. allow root user to log in: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/V2V_Guide/Preperation_Before_the_P2V_Migration-Enable_Root_Login_over_SSH.html
12. cd /var/lib/startuple-be && rsync --ignore-existing --recursive root@gonogo:/var/lib/anttiproject-be/  .
13. copy db genom dump och restore
14. copy bin folder to /var/www/html/startuple/bin
15. enable httpd to speak freely:/usr/sbin/setsebool httpd_can_network_connect true
16. done
 
(for reference only: (we wrote our oen class for apache) Installing puppet class for apache vhosts and settings:

https://forge.puppetlabs.com/puppetlabs/apache

-.puppet module install puppetlabs-apache

https://docs.puppetlabs.com/guides/install_puppet/install_el.html

https://access.redhat.com/documentation/en-US/Red_Hat_Subscription_Management/1/html/RHSM/supplementary-repos.html

3. created puppet classes for setting up users, apache, git, "continous delivery" and..
