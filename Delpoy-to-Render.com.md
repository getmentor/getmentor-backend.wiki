1. Создайте на [render.com](https://render.com/) **базу данных** на Postgres, скопируйте `Internal Database URL`, оно пригодится позднее.

2. Создайте новый **веб-сервис**, подключите к нему ваш репозиторий. Имя — любое, но лучше `<nickname>-getMentor.backend`, чтобы не мешать другим.

3. Нажмите **Advanced** для дополнительных настроек.

* Нажмите **Add Secret file**. 
* Имя файла - `.env`. 
* Содержимое
   * APP_KEY=base64:0rCltaX4I+5XykmjucpArDvHCtyCxTV+gODUsU6YcDs=
     > выполните в терминале `php artisan key:generate --show` получившееся значение вставьте в поле `APP_KEY`
   * APP_DEBUG=true
   * DATABASE_URL=\<Internal Database URL\>
     > В DATABASE_URL должен быть коннект (internal url) для подключения к БД.
   * DB_CONNECTION=pgsql

4. Dockerfile Path - ./Dockerfile

И создаем сервис. Он должен будет задеплоиться и при старте автоматом выполнить миграцию и стартануть.