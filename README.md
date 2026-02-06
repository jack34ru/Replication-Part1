# Домашнее задание к занятию «Репликация и масштабирование. Часть 1» - Кузнецов Евгений Александрович

### Задание 1

На лекции рассматривались режимы репликации master-slave, master-master, опишите их различия.

*Ответить в свободной форме.*

### Решение 1

На master-slave запись и обновление данных идет только на master, slave доступен только для чтения. А на master-master каждый сервер может читать и записывать данные.

### Задание 2

Выполните конфигурацию master-slave репликации, примером можно пользоваться из лекции.

*Приложите скриншоты конфигурации, выполнения работы: состояния и режимы работы серверов.*

### Решение 2

Скриншот 1 к заданию 2 (Запущенные контейнеры с mysql master и slave)  
![Screen 1](https://github.com/jack34ru/Replication-Part1/blob/main/screenshots/Screenshot_166.png)

Скриншот 2 к заданию 2 (проверка конфига что репликация включена)  
![Screen 1](https://github.com/jack34ru/Replication-Part1/blob/main/screenshots/Screenshot_167.png)

Скриншот 3 к заданию 2 (проверка работы репликации)  
![Screen 1](https://github.com/jack34ru/Replication-Part1/blob/main/screenshots/Screenshot_168.png)