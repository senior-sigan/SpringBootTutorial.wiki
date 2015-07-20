Добавляем в `pom.xml` библиотеку [thymeleaf](http://www.thymeleaf.org/). К сведению эта библиотека не основана на jsp. Это шаблонизатор для HTML5 и XML.  [Чем отличается jsp от thymeleaf](https://spring.io/blog/2012/10/30/spring-mvc-from-jsp-and-tiles-to-thymeleaf)

```xml
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

Так как эта библиотека уже интегрирована в `spring-boot` нам не нужно создавать `bean` с конфигурацией для нее. 

По-умолчанию все шаблоны должны находиться в `src/main/resources/templates`. Поэтому создаем шаблон `index.html` по адресу `src/main/resources/templates/home`. А в контроллере `HomeController#index` убираем аннотацию `@ResponseBody` и возвращаем строку `"home/index"`. 

```html
<!DOCTYPE HTML>
<html xmlns:th="http://www.thymeleaf.org" lang="en">
<head>
    <meta charset="UTF-8" />
    <title>SpringBootTutorial</title>
</head>
<body>
    <h1>Hello Spring Boot</h1>
</body>
</html>
```

```java
@Controller
public class HomeController {
    @RequestMapping(value = "/")
    public String index() {
        // Так как нет аннотации @ResponseBody, то spring будет искать шаблон по адресу home/index
        // Если шаблона не будет найдено, то вернется 404 ошибка
        return "home/index";
    }
}
```

Обратите внимание, что `thymeleaf` проверяет html на валидность, поэтому иногда можете получать 500 ошибку, если неправильно написали html: забыли закрыть тэг, например.