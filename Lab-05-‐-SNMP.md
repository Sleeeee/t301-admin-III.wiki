Authors : CARMO SILVEIRINHA Tiago, HERTMANS Mathéo, STAS Justin

Date : 04/12/2025

## Introduction

<details>
<summary>Click to open</summary>

In this lab, we will deploy an infrastructure monitoring service, LibreNMS, on our Proxmox infrastructure. We will thoroughly follow the [documentation](https://docs.librenms.org/Installation/Install-LibreNMS/) found on their official website. We will start off a fresh Debian 13 VM as setup in the previous labs.
</details>

## Installation
<details>
<summary>Click to open</summary>

Let's start by installing the required dependencies : 

```
apt update
apt install acl ca-certificates curl fping git graphviz imagemagick lsb-release mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-mbstring php-mysql php-snmp php-xml php-zip python3-command-runner python3-dotenv python3-pip python3-psutil python3-pymysql python3-redis python3-setuptools python3-systemd rrdtool snmp snmpd unzip wget whois
```

Next step is to create a dedicated user for LibreNMS, and to clone the repository in our `/opt` directory : 

```
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
cd /opt
git clone https://github.com/librenms/librenms.git
```

We also need to grant the `librenms` user and group full access to the directory, and deny other users R/W privilege : 

```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

We can now download PHP dependencies, by installing the composer package and running the PHP wrapper script. As the `librenms` user : 
```
wget https://getcomposer.org/composer-stable.phar
mv composer-stable.phar /usr/bin/composer
chmod +x /usr/bin/composer

su - librenms
./scripts/composer_wrapper.php install --no-dev exit
```

After that, we can set the timezone corresponding to our actual location (Belgium). We will modify files `/etc/php/8.3/fpm/php.ini` and `/etc/php/8.3/cli/php.ini` to contain `Europe/Brussels`, and execute the following command to set the system timezone : 

```
timedatectl set-timezone Europe/Brussels
```

</details>
