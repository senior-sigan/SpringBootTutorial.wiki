TODO:

1) добавляем в pom.xml зависимость от psql runtime. Удаляем hsql зависимость

2) делаем специальную миграцию для постгреса. Удаляем которая для hsql, так как синтаксис sql этих СУБД не совпадает. 

3) Проверяем что все имена колонок в новой миграции разрешены. `name` в постгресе это зарезервированное слово, поэтому переименую колонку в full_name или username. 

4) Проверяем mapper чтобы он мапил full_name из sql в name в java объекте.

5) добавляем настройки для psql в application.yml, а именно url(url,port,dbname), username, password

6) создаем пользователя в psql, создаем БД.

```sh
sudo -u postgres psql
```

```sql
ALTER USER tutorial PASSWORD 'tutorialpwd';
CREATE DATABASE tutorial_dev OWNER tutorial;
```

Смотреть изменения тут: https://github.com/blan4/SpringBootTutorial/commit/1dba85d5fd478637379a3778eed30129b211cfbd