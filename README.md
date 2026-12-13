# tftp-server-linux
How to create tftp server on linux 

# 1. Обновляем пакеты и устанавливаем сам пакет tftp (представлено для red hat)
```bash
#Обновление
dnf update
#Установка
dnf install https://yum.oracle.com/repo/OracleLinux/OL8/appstream/x86_64/getPackage/xinetd-2.3.15-25.el8.x86_64.rpm -y 
```

# 2. Создание файла и директории,  где будут хранится конфинг
## Создание конфига
```bash
nano /etc/xinetd.d/tftp
```



config 

```bash
# default: off
# description: The tftp server serves files using the trivial file transfer \
#       protocol.  The tftp protocol is often used to boot diskless \
#       workstations, download configuration files to network-aware printers, \
#       and to start the installation process for some operating systems.
service tftp
{
        socket_type             = dgram
        protocol                = udp
        wait                    = yes
        user                    = root
        server                  = /usr/sbin/in.tftpd
        server_args             = -v -s /var/lib/tftpboot
        disable                 = no
        per_source              = 11
        cps                     = 100 2
        flags                   = IPv4
        port                    = 69
}
```
## Создание директории, настройка прав для папки
Создание директории
```bash
mkdir /tftp
```
Настройка прав 
для Debian/Ubuntu
```bash
chown tftp:tftp /tftp
```
Для red hat 
```bash
chown in.tftpd:in.tftpd /tftp
```

# 3. Запуск и проверка
Запуск
```bash
systemctl enable --now tftp
```

проверка желательно провести на другом сервере

```bash
#Установка клиента
dnf install tftp
#Проверка

tftp 10.5.10.10
get test

```
