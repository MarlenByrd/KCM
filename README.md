# 🐳 Docker + Nginx Lab

## 📌 Описание работы

В данной лабораторной работе была выполнена установка и настройка веб-сервера Nginx с использованием Docker.
Также был создан собственный Docker-образ с кастомной HTML-страницей.

---

## ⚙️ 1. Проверка установленного Docker

```bash
docker --version
```

📸 Результат:

![docker version](./screens/docker_version.png)

---

## 📥 2. Загрузка образа Nginx

```bash
docker pull nginx
```

📸 Результат:

![docker pull](./screens/docker_pull.png)

---

## 📦 3. Просмотр доступных образов

```bash
docker images
```

📸 Результат:

![docker images](./screens/docker_images.png)

---

## 🚀 4. Запуск контейнера Nginx

```bash
docker run -d -p 8080:80 --name mynginx nginx
```

После запуска контейнера открываем в браузере:

```
http://localhost:8080
```

📸 Результат:

![nginx default](./screens/nginx_default.png)

---

## ✏️ 5. Изменение содержимого страницы внутри контейнера

Подключение к контейнеру:

```bash
docker exec -it mynginx bash
```

Переход в директорию:

```bash
cd /usr/share/nginx/html
```

Изменение файла:

```bash
echo "<h1>My custom page</h1>" > index.html
```

📸 Результат:

![edit page](./screens/edit_page.png)

---

## 🏗️ 6. Создание собственного Docker-образа

### Dockerfile:

```Dockerfile
FROM nginx
COPY index.html /usr/share/nginx/html/index.html
```

Сборка образа:

```bash
docker build -t mynginx:v2 .
```

📸 Результат:

![docker build](./screens/docker_build.png)

---

## ▶️ 7. Запуск собственного образа

```bash
docker run -d -p 8082:80 mynginx:v2
```

---

## 🌐 8. Проверка результата

Открываем:

```
http://localhost:8082
```

📸 Результат:

![final page](./screens/final_page.png)

---

## 🐳 Дополнительно: запуск через Docker Compose

```bash
docker-compose up -d
```

---

## 📁 Структура проекта

```
nginx-docker-app/
│
├── docker-compose.yml
├── Dockerfile
├── index.html
├── nginx/
│   └── nginx.conf
├── README.md
└── screens/
```

---

## 🧠 Вывод

В ходе лабораторной работы были получены практические навыки:

* работы с Docker
* загрузки и использования готовых образов
* запуска контейнеров
* взаимодействия с контейнером через терминал
* создания собственного Docker-образа
* настройки веб-сервера Nginx

Docker значительно упрощает развертывание приложений и делает процесс разработки более удобным и быстрым.

---
# KCM
