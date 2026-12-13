```
Тема: Фильтрация трафика - iptables 

Задание:
1. реализовать knocking port
* centralRouter может попасть на ssh inetrRouter через knock скрипт
пример в материалах.
2. добавить inetRouter2, который виден(маршрутизируется (host-only тип сети для виртуалки)) с хоста или форвардится порт через локалхост.
3. запустить nginx на centralServer.
4. пробросить 80й порт на inetRouter2 8080.
5. дефолт в инет оставить через inetRouter.

Решнеие:
Клонируем репозиторий: 
git clone https://github.com/ivanov00111879/iptables

В систему импортирован box ubuntu-26:
ubuntu@HOST:~/iptables$ vagrant box list
ubuntu-26   (virtualbox, 0, (amd64))

Запускаем стенд:
cd iptables/
vagrant up
```

Проверим Port Knocking
<img width="869" height="655" alt="1" src="https://github.com/user-attachments/assets/903b8a89-4783-43ae-863d-b90369b7acf3" />

```
Проверим Nginx
```
<img width="617" height="237" alt="2" src="https://github.com/user-attachments/assets/2a928d48-4d88-44fd-bea3-714a8e272709" />
```

Проверим маршрут по умолчанию в интернет
```

<img width="989" height="183" alt="3" src="https://github.com/user-attachments/assets/1ae124e4-e9f9-404c-ab51-2861faa23ff3" />
