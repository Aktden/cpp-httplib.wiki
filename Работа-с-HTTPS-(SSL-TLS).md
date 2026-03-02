**Настройка HTTPS-сервера с OpenSSL**

Для создания защищенного сервера используйте `httplib::SSLServer` вместо `httplib::Server`. Ему нужны пути к файлам сертификата и приватного ключа в формате PEM.

<img width="810" height="296" alt="image" src="https://github.com/user-attachments/assets/e9d1485b-6ffa-4881-9e18-1a711abb5cf6" />

**Создание самоподписанного сертификата для тестирования**

<img width="665" height="91" alt="image" src="https://github.com/user-attachments/assets/f8374bd9-5da9-4a2f-8755-5ec8ce7473b2" />

**Дополнительные настройки SSL**

<img width="601" height="347" alt="image" src="https://github.com/user-attachments/assets/dcf736dd-915a-4ef8-b5cf-e79d6f45bf85" />

**Настройка HTTPS-клиента**

HTTPS-клиент создается точно так же, как HTTP, но с URL на https://. Библиотека автоматически устанавливает защищенное соединение.

<img width="481" height="230" alt="image" src="https://github.com/user-attachments/assets/3574bc20-ece3-45ba-9cba-f648a313c128" />

**Работа с самоподписанными сертификатами**

При разработке часто используются самоподписанные сертификаты. По умолчанию клиент отвергнет такое соединение. Есть несколько способов это обойти.

**Отключение проверки (только для разработки!)**

<img width="605" height="121" alt="image" src="https://github.com/user-attachments/assets/ad805f3b-27c0-4720-b1a8-f960291f3422" />

Добавление самоподписанного сертификата в доверенные

<img width="627" height="210" alt="image" src="https://github.com/user-attachments/assets/69a0709f-de62-4b8b-89c3-15c3fbe40faf" />

**Валидация сертификатов**

**Проверка сертификата сервера на клиенте**

<img width="739" height="486" alt="image" src="https://github.com/user-attachments/assets/76e09e88-3acb-4671-acbf-672cd46d7485" />
