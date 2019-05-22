### Все репозитории при инициализации получают город, с которым работают: `val someRepository = new Repository("cityName")`
***
## Station
* `getAll: Future[List[Station]]` - Возвращает список всех станций в городе.
* `getAllByLine(lineId: Int): Future[List[Station]]` - Возвращает список всех станций на указанной линии.
* `getById(stationId: Int): Future[Station]` - Возвращает станцию с указанным id.
* `getByName(stationName: String): Future[Station]` - Возвращает станцию с указанным названием.
* `create(params: Station): Future[String]` - Создает в базе данных новую строку с указанными данными станции. В случае - успеха возвращает сообщение о том, что новая строка добавлена в таблицу.
* `update(stationId: Int, params: Station): Future[String]` - Обновляет в базе данных в таблице станций строку с указанным id. В случае - успеха возвращает сообщение о том, что строка обновлена.
* `delete(stationId: Int): Future[String]` - Удаляет из таблицы станций строку с заданным id. В случае - успеха возвращает сообщение о том, что строка удалена.
***