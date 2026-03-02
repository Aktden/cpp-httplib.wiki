**Создание экземпляра сервера**

Создание сервера — это просто объявление объекта класса `httplib::Server`

<img width="291" height="144" alt="image" src="https://github.com/user-attachments/assets/0aba1047-8e21-4154-ae59-5e7bb1add2ba" />

**Обработка GET-запросов**

Для обработки GET-запросов используется метод `Server::Get`, который принимает путь и функцию-обработчик. Обработчик получает объекты `Request` и `Response`

<img width="718" height="270" alt="{55D9BA1D-4AFE-49C2-8759-B4F6C97BA11F}" src="https://github.com/user-attachments/assets/af0655ef-3f8e-45c0-bf85-af3f2d360e5c" />


**Обработка POST-запросов**

POST-запросы обрабатываются аналогично, с помощью метода `Server::Post`. Тело запроса доступно через `req.body`

<img width="666" height="103" alt="image" src="https://github.com/user-attachments/assets/2c6c6bfc-6f21-4fde-bef0-4601a5c5a056" />

**Формирование HTTP-ответов**

Основной способ вернуть данные клиенту — `res.set_content()`. Вы также можете явно установить код статуса и заголовки.

<img width="747" height="188" alt="image" src="https://github.com/user-attachments/assets/edaa08e8-0b2f-4e08-80d2-3e9903a52fa5" />

**Запуск сервера и прослушивание порта**

Чтобы запустить сервер, вызовите метод `listen`, указав хост и порт

<img width="615" height="286" alt="image" src="https://github.com/user-attachments/assets/f9f2f1db-2d66-4f31-beae-db5421be2369" />
