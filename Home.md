## guide to set up a gonogo using puppet stand alone 
ON SERVER
1. sudo rpm -ivh http://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm

1. yum install puppet

1. yum install git (to get the puppet classes)

1. yum install vim

1.  yum install wget

1. change the .ssh/config file to match server where repos shall be updated from.

1. cd /root && git clone <this repo>

1. cd /etc/puppet/ && rm modules -r && ln /root/puppetmodules/ modules -s

1. puppet module install puppetlabs-postgresql

1. puppet apply /etc/puppet/modules/gonogotrigger/manifests/init.pp

1. setup some manual stuff: like passwords for users and allow password authentication as root
  1. alter /etc/ssh/sshd_config: PasswordAuthentication yes
  1. restart sshd: /etc/init.d/sshd restart
  1. passwd jonas
  1. etc..

1. install maven. not in a yum repo:
  1. sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
  1. sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
  1. sudo yum install -y apache-maven
  1. mvn --version

1. (on windows computer that has access to old db) copy db genom dump och restore using a 'correctly setup pgAdmin' (in below case windows)
  1. C:\Program Files (x86)\pgAdmin III\1.20\pg_dump.exe --host <gonogoaddress> --port 5432 --username "gonogo" --no-password  --format custom --blobs --verbose --file "gonogo" "gonogo"
1. (back to server) enable httpd to speak freely:/usr/sbin/setsebool httpd_can_network_connect true
1. compile start application and tail log file:  /tmp/gonogo-be.sh

## create a csr file send it to a CA and install the cert
  1. goto /usr/lib/jvm/java-1.7.0-openjdk-1.7.0.85-2.6.1.2.el7_1.x86_64/jre/lib/security/
  (which symlinks to /etc/pki/ca-trust/extracted/java)
cacerts
http://www.thawte.nl/en/support/manuals/java/java+based+webserver/keytool+commands/

Generate a Java keystore and key pair
keytool -genkey -alias mydomain -keyalg RSA -keystore keystore.jks

  1. keytool -genkey -alias gonogo -keyalg RSA -keystore /root/cert/gonogo/keystore.jks -keysize 2048
  1. self signed 
    1. keytool -export -alias gonogo -file /root/cert/gonogo.crt -keystore /root/cert/gonogo/gonogo.jks
  1. CA signed
    1.  keytool -certreq -keystore /root/cert/gonogo/gonogo.jks -alias gonogo -file /root/cert/gonogo.csr
    1.  pay a CA and get a crt file back that can be installed below
  1. cd /etc/pki/ca-trust/extracted/java && keytool -import -trustcacerts -alias gonogo -file /root/cert/gonogo/gonogo.crt -keystore cacerts 

  1. then limit the supported cipher suits to these:
        - TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256
       - TLS_RSA_WITH_AES_128_CBC_SHA
       - TLS_RSA_WITH_AES_128_CBC_SHA
       - TLS_RSA_WITH_AES_256_CBC_SHA
       - TLS_ECDH_ECDSA_WITH_RC4_128_SHA
       - TLS_ECDH_ECDSA_WITH_AES_128_CBC_SHA
       - TLS_ECDH_ECDSA_WITH_AES_256_CBC_SHA
       - TLS_ECDH_RSA_WITH_RC4_128_SHA
       - TLS_ECDH_RSA_WITH_AES_128_CBC_SHA
       - TLS_ECDH_RSA_WITH_AES_256_CBC_SHA
       - TLS_ECDHE_ECDSA_WITH_RC4_128_SHA
       - TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA
       - TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA
       - TLS_ECDHE_RSA_WITH_RC4_128_SHA
       - TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA
       - TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA
       - TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA
       - TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA
       - TLS_ECDHE_ECDSA_WITH_3DES_EDE_CBC_SHA
       - TLS_ECDHE_RSA_WITH_3DES_EDE_CBC_SHA
       - TLS_ECDH_ECDSA_WITH_NULL_SHA
       - TLS_ECDH_RSA_WITH_NULL_SHA
       - TLS_ECDHE_ECDSA_WITH_NULL_SHA
       - TLS_ECDHE_RSA_WITH_NULL_SHA



## for reference only: (we wrote our own class for Apache) 
Installing puppet class for Apache vhosts and settings:
https://forge.puppetlabs.com/puppetlabs/apache
-.puppet module install puppetlabs-apache

##Good to know how to do:
1. allow root user to log in: https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/V2V_Guide/Preperation_Before_the_P2V_Migration-Enable_Root_Login_over_SSH.html
1. when / if we want to sync over some pictures
  1. cd /var/lib/gonogo-be && rsync --ignore-existing --recursive root@gonogo:/var/lib/gonogo-be/  .



https://docs.puppetlabs.com/guides/install_puppet/install_el.html

https://access.redhat.com/documentation/en-US/Red_Hat_Subscription_Management/1/html/RHSM/supplementary-repos.html

3. created puppet classes for setting up users, apache, git, "continous delivery" and..
