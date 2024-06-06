Для отправки запроса на выход необходимо сделать следующее:
    1. В заголовок http-запроса с ключом Authorization положить токен доступа в следующем формате: Bearer <access_token>.
    ![image](https://github.com/kaiffan/social_network/assets/87236509/ec8f21e0-8fb7-4084-9368-6a88d5bde15b)
    2. В тело запроса поместить refresh_token.
    ![image](https://github.com/kaiffan/social_network/assets/87236509/6ba1b892-2ce5-4abe-81a2-efb96fd8bfda)
    3. Отправить запрос и получить код возврата - 204
Выход из системы сделан!

