# Миграции

Добавляем зависимости для flyway (дополнительно должны быть подключены spring-boot-starter-jdbc, postgresql, mybatis, mybatis-spring)

```xml
<dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>

        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <version>9.4-1201-jdbc41</version>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.2.8</version>
        </dependency>

        <!-- mybatis integration lib for spring -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
            <version>1.2.3</version>
        </dependency>

        <!-- flyway is db migration tool -->
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
            <version>3.2.1</version>
        </dependency>
</dependencies>
```

Добавляем файл конфигурации flyway.

```java
/**
 * /src/main/java/it/sevenbits/springboottutorial/config/DatabaseConfig.java
 */
package it.sevenbits.springboottutorial.config;

import org.apache.ibatis.session.SqlSessionFactory;
import org.flywaydb.core.Flyway;
import org.mybatis.spring.SqlSessionFactoryBean;
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import javax.sql.DataSource;

@Configuration
@MapperScan(basePackages = "it.sevenbits.springboottutorial.core.mappers")
public class DatabaseConfig {
    @Autowired
    private DataSource dataSource;

    @Bean(initMethod = "migrate")
    public Flyway flyway() {
        Flyway flyway = new Flyway();
        flyway.setDataSource(dataSource);
        return flyway;
    }

    @Bean
    public SqlSessionFactory sqlSessionFactory() throws Exception { 
        SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
        bean.setDataSource(dataSource);
        return bean.getObject();
    }
}
```

Создаем первую миграцию в каталоге `/src/main/resources/db/migration/`  V2015.30.07.11.50__Baseline.sql.

Очень важно, чтобы имя миграции начиналось с большой буквы `V`, далее идет номер версии в формате даты `yyyy.dd.mm.hh.MM` разделенные точками, потом **ДВА** нижних подчеркивания `__` а потом любое описание миграции.

Миграции не модифицируются, они только добавляются!

### Полезно почитать

- [Документация flyway](http://flywaydb.org/documentation/)
- [Версионная миграция структуры базы данных: основные подходы](http://habrahabr.ru/post/121265/)
- [Spring референс](http://docs.spring.io/spring-boot/docs/current/reference/html/howto-database-initialization.html)