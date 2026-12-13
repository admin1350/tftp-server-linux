# tftp-server-linux
How to create tftp server on linux 

# 1. Обновляем пакеты и устанавливаем сам пакет tftp (представлено для red hat)
```bash
#Обновление
dnf update
#Установка
dnf install tftp-server
```

# 2. Создание файла и директории,  где будут хранится конфинг
## Создание конфига
```bash
cd /etc/default
sudo nano tftpd-hpa
```
Описание конфига 
Конфигурационный файл tftpd-hpa содержит следующие дефолтные настройки:

    TFTP_USERNAME – содержит имя пользователя, от которого производится запуск tftp-сервера – tftp;
    TFTP_DIRECTORY – устанавливает имя директории, к которой будет производиться подключение через TFTP – /srv/tftp;
    TFTP_ADDRESS – содержит номер порта, через который будет установлено соединение с tftp-сервером – 69;
    TFTP_OPTIONS – параметры запуска tftp-сервера, где параметр --secure – это функция безопасности, которая означает изменение каталога TFTP на значение, заданное в переменной TFTP_DIRECTORY при автоматическом подключении к tftp-серверу. Также в данной переменной вы можете указать параметр --create, который позволяет производить запись в директорию tftp-сервера. Если параметр --create отсутствует, вы будете иметь доступ к директории только на чтение.

Например, на нашем тестовом сервере мы изменим директорию, к которой будет производиться подключение, на /tftp/. А также добавим параметр --create в строку TFTP_OPTIONS.

![Photo config](https://ruvds.com/wp-content/uploads/2023/12/1-2.png)

config 
```bash
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/tftp"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure --create"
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
