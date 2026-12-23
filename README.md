## Linux-Base


для начала подключись к линуксу 
скачай докер 'docker-compose -y'

структура:
-  ~/nginx-project/html/index.html
-  ~/nginx-project/docker-compose.yml


#index.html 
базово в интернете ищешь первые строки index.html и расписываешь примерно так 

nano index.html
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Моя страница</title>
</head>
<body>
    <h1>Иванов Иван Иванович</h1>
    <h2>Группа: 55-01</h2>
</body>
</html>
```
в docker-compose примерно вот так 
nano docker-compose.yml
```html
version: '3'
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
    restart: always
```


все дальше просто поднимаешь через
docker-compose up -d 
ищешь ip a 
и коннект
http://<IP_вашей_ВМ>:8080


##2

создаешь юзера через useradd -m -s /bin/bash фамилия 
passwd фамилия 


по аналогии других 5 пользователей

создаешь или ищешь /etc/sudoers.d/user03
туда впихиваешь переменную 
echo "user03 ALL=(ALL) ALL"
и ставишь доступ для этой дириктории 440 владелец чтение, группы чтение, ост запрет.
chmod 440 /etc/sudoers.d/user03


дальше выходишь из директории ~
ищешь директорию nologin 
which 
дальше usermod -s ПУТЬ ЮЗЕР


тут легко создаешь группу groupadd НАЗВАНИЕ 
и добавляешь пользователей 
usermod -aG ГРУППА ПОЛЬЗОВАТЕЛЬ


дальше создаешь новую директорию у USER04 
- mkdir -p /home/user04/files
заполняешь файлами 
- bash -c 'echo "Содержимое файла 1" > /home/user04/files/file1.txt'
- bash -c 'echo "Содержимое файла 2" > /home/user04/files/file2.txt'
ЛИБО ЧЕРЕЗ NANO
и объединяешь
- cat /home/user04/files/file1.txt /home/user04/files/file2.txt > /home/user04/files/allfiles.txt
