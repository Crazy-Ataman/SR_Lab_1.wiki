____
# Lab 5 (Jenkinss: Windows and Linux)
____
# I Can Win
Создайте задачу, которая будет делать следующее:
* Клонировать проект https://github.com/vitalliuss/helloci
* Запускать тесты из проекта в директори Java с помощью цели mvn test

Настройте билд триггеры таким образом, чтобы задача выполнялась раз в 5 минут

![image](https://user-images.githubusercontent.com/90153160/197394631-784bbee6-e490-4c43-904d-33064cd4ae7e.png)
![image](https://user-images.githubusercontent.com/90153160/197394646-ec5b39c0-26f3-4322-91c6-f11c299440f8.png)
![image](https://user-images.githubusercontent.com/90153160/197394664-827fb19c-5281-4f66-8a8c-f5cfe07e8ece.png)
![image](https://user-images.githubusercontent.com/90153160/197394687-ac9733b6-e8fc-4d2a-b753-72c2a377367a.png)

# Bring It On
Создайте задачу которая будет делать следующее:
* Клонировать проект https://github.com/vitalliuss/helloci
* Запускать тесты из проекта в директори Java с помощью цели mvn test

Настройте билд триггеры:

Запуск тестов не позднее чем через 5 минут после коммита в git

Каждый будний день в полночь

Опубликуйте файл “Java\target\surefire-reports\com.github.vitalliuss.helloci.AppTest.txt” как артефакт
![image](https://user-images.githubusercontent.com/90153160/197394899-ed69d691-38ff-4a35-9e5d-7e1732ce7c3a.png)
![image](https://user-images.githubusercontent.com/90153160/197394933-bdd74f0d-2965-4aab-b592-2d5661e7f2c0.png)
![image](https://user-images.githubusercontent.com/90153160/197394942-cad7c86d-bc19-4ed8-8401-b39c20398706.png)
![image](https://user-images.githubusercontent.com/90153160/197394992-e34befae-21a3-449c-abca-e8e12615753f.png)
![image](https://user-images.githubusercontent.com/90153160/197394998-9804e00f-a6ab-40cf-97ac-8e5dbb495d32.png)

# Hurt Me Plenty
Сменить порт сервера на 8081

Создать ноду и настроить сервер так, чтобы джоба выполнялась только на slave ноде

Настроить Job Config History и thinBackup
![image](https://user-images.githubusercontent.com/90153160/197395260-88fe0447-082f-4f3e-a816-50ba1210f8a1.png)
![image](https://user-images.githubusercontent.com/90153160/197395290-3569692f-c5b6-4c96-8b02-9aa374a187dc.png)
![image](https://user-images.githubusercontent.com/90153160/197395340-296b6cc1-7ded-4680-b483-b14797374325.png)
![image](https://user-images.githubusercontent.com/90153160/197395363-84961a01-304c-4b7e-ab64-104195b0b54f.png)

# Hardcore
Создать пользователя user и дать ему права на просмотр джоб Jenkins, но без возможности записи или смены настроек

Создать параметризованную джобу HelloUser, которая будет спрашивать в качестве параметра имя пользователя (username) и писать в консоль "Hello, username!".

С помощью цели  mvn cobertura:cobertura измерьте покрытие кода юнит-тестами (code coverage) и опубликуйте на странице джобы в виде графика
![image](https://user-images.githubusercontent.com/90153160/197395586-3c1cea9c-081a-403f-a707-ba4f08d6cbb7.png)
![image](https://user-images.githubusercontent.com/90153160/197395605-ee052561-17a7-480c-8f65-2e3c471e5781.png)
![image](https://user-images.githubusercontent.com/90153160/197395619-64ed11ec-313e-4704-8166-45b505a583ad.png)
![image](https://user-images.githubusercontent.com/90153160/197395660-5f831af1-a627-4cfc-bda8-709348f44fdc.png)
![image](https://user-images.githubusercontent.com/90153160/197395675-fd9eb88c-d064-4802-9e80-252a6fb0c233.png)

# Nightmare!
Все тоже самое но запустить на линуксе.

![image](https://user-images.githubusercontent.com/90153160/197408177-6c1dede9-7ce9-4faf-842d-a00a08c0da5d.png)
![image](https://user-images.githubusercontent.com/90153160/197408164-ff14946b-01a3-478b-98bb-7bcb5997adbb.png)

Результаты что и раньше: все работает.


