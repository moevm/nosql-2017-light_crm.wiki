## Нереляционная модель данных 

### Графическое представление
![](http://www.picshare.ru/uploads/171214/6mzfkVA06O.jpg)
### Описание назначений коллекций, типов данных и сущностей

В рамках данной реализации предусмотрено использование 3-х коллекций:  Users, Visitors, Site;

Коллекция Users хранит все данные о людях в следующей форме:

| Object            | Description          |
|-------------------|----------------------|
| _key (string)     | User id              |
| username (string) |  nickname            |
| sex (string)      |  sex                 |
| birthday (date)| birthday             |
| registration_date (date) | Date of registration |


Коллекция Visitors хранит все данные о людях в следующей форме:

| Object            | description           |
|-------------------|-----------------------|
| _key (string)     | User daily number     |
| user_id (integer) | User id               |
| visit (date)   | Visit's time and date |
| browser (string)  | Browser type          |

Коллекция Site хранит основные данные о сайте в следующей форме:

| Object                | Description      |
|-----------------------|------------------|
| _key(string)          | Site name        |
| site_name (string)    | Site name        |
| site_address (string) | Site address     |
| hosting (string)      | Site hosting     |
| ip_address (string)   | Site IP          |
| site_descr (string)   | Site description |
| site_logo (string)    | Site logo url    |

### Оценка удельного объема информации, хранимой в модели 


Для 1-го объекта "User" - 64 байт (в среднем):  

_key (string) - 6-8 байт;   
username (string) - В среднем, 10 символов - 10 байт;   
sex (string) - 4-6 байт;  
birthday (date) - 20 байт;   
registration_date (date) - 20 байт;  


Для 1-го объекта "Visitor" - 46 байт (в среднем):

_key(string) - string, 6-8 байт;   
user_id (integer) - Integer, 8 байт;  
visit (date) - 20 байт;  
browser (string) - В среднем, 10 символов - 10 байт;  

### Запросы к модели, с помощью которых реализуются сценарии использования

* Возраст пользователей:

`
    FOR user IN Users  
        RETURN CONCAT(user.name, "'s age is ", user.age)  
`
* Браузер:

`
    FOR user IN Users  
        COLLECT WITH COUNT INTO length browser = user.browser  
        RETURN CONCAT(browser, ", count - ", length)  
`
* Регистрации/день:

`
    FOR user IN Users  
        COLLECT WITH COUNT INTO length registration_date = user.registration_date  
        RETURN CONCAT(registration_date, ", count - ", length)  
`
* Регистрации/месяц:

`
    FOR user IN Users  
        COLLECT WITH COUNT INTO length registration_date = DATE_MONTH(user.registration_date)  
        RETURN CONCAT(registration_date, ", year - ", DATE_YEAR(user.registration_date), ", count - ", length)   
`
* Пол:

 `  
    FOR user IN Users  
        COLLECT WITH COUNT INTO length sex = user.sex  
        RETURN CONCAT(sex, ", count - ", length)    
`
* Посетители/день:

`
    FOR visitor IN Visitors  
        COLLECT WITH COUNT INTO length visit = visitor.visit  
        RETURN CONCAT(visit, ", count - ", length)  
`
* Посетители/месяц:


`    FOR visitor IN Visitors  
        COLLECT WITH COUNT INTO length visit = DATE_MONTH(visitor.visit)  
        RETURN CONCAT(visit, ", year - ", DATE_YEAR(visitor.visit), ", count - ", length)  
`
## SQL модель  
На примере СУБД Access.  
  
**Таблицы:**   
![](http://s11.radikal.ru/i183/1710/d0/8e5dd515d3ee.png)  
  
**Пример данных:**  
![](http://s019.radikal.ru/i603/1710/60/55961e087540.png)
![](http://s04.radikal.ru/i177/1710/86/0c444f6b3b4d.png)  

**Запросы:**  
* Возраст пользователей  
`SELECT Round((Date()-[users].[birthday])/365,0) AS Age, Count(users.id) AS Total, Round(Count(Age)/(SELECT Count(*) FROM users),2) AS Total_per
FROM users
GROUP BY Round((Date()-[users].[birthday])/365,0);`  
![](http://s018.radikal.ru/i524/1710/28/ac5ee658f22e.png)  
  
* Браузер  
`SELECT visitors.browser, Count(visitors.browser) AS Total, Round(Count([visitors].[browser])/(SELECT Count(*) FROM visitors),2) AS Total_per
FROM visitors
GROUP BY visitors.browser;`  
![](http://s019.radikal.ru/i633/1710/2c/b50122608ff9.png)  
  
* Регистрации/день  
`SELECT DateValue([users].[registration_date]) AS [Date], Count(users.registration_date) AS Total
FROM users
GROUP BY DateValue([users].[registration_date]);`  
![](http://s018.radikal.ru/i502/1710/8e/0e247662d90e.png)  
  
* Регистрации/месяц  
`SELECT Month([users].[registration_date]) AS [Month], Year([users].[registration_date]) AS [Year], Count(users.id) AS Total
FROM users
GROUP BY Month([users].[registration_date]), Year([users].[registration_date]);`  
![](http://s41.radikal.ru/i094/1710/50/48373846ce63.png)  
  
* Пол  
`SELECT users.sex, Count(users.sex) AS Total, Round(Count(users.sex)/(SELECT Count(*) FROM users),2) AS Total_per
FROM users
GROUP BY users.sex;`  
![](http://s019.radikal.ru/i630/1710/78/f88159212d0f.png)  
  
* Посетители/день  
`SELECT DateValue([visitors].[visit]) AS [Date], Count(visitors.user_id) AS Total
FROM visitors
GROUP BY DateValue([visitors].[visit]);`  
![](http://s018.radikal.ru/i510/1710/e5/33c7f74b8752.png)  
  
* Посетители/месяц  
`SELECT Month([visitors].[visit]) AS [Month], Year([visitors].[visit]) AS [Year], Count(visitors.user_id) AS Total
FROM visitors
GROUP BY Month([visitors].[visit]), Year([visitors].[visit]);`  
![](http://s014.radikal.ru/i326/1710/f9/80ae59ff90ca.png)

### Удельный объем информации - где данные занимают больший объем при прочих равных
В NoSQL-реализации пришлось бы выделить примерно 64N + 46M байт, где N - количество зарегистрированных пользователей, M - количество посетителей.  
В то же время в SQL-реализации пришлось бы выделить примерно 64N + 46M байт, где N - количество зарегистрированных пользователей, M - количество посетителей.  
Таким образом, при прочих равных условиях обе модели данных по занимаемому объему данных находятся в паритете.  

### Вывод - что лучше, SQL или NoSQL модель

Нереляционная модель имеет преимущество по времени выполнения и объему запросов перед реляционной. Объем нереляционной базы примерно сопоставим с объемом SQL базы.