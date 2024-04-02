# insert region

``` region
INSERT INTO public.profiles_region (id, name_eng, name_ukr)
VALUES
(1, 'Vinnytsia Oblast', 'Вінницька область'),
(2, 'Volyn Oblast', 'Волинська область'),
(3, 'Dnipropetrovsk Oblast', 'Дніпропетровська область'),
(4, 'Donetsk Oblast', 'Донецька область'),
(5, 'Zhytomyr Oblast', 'Житомирська область'),
(6, 'Zakarpattia Oblast', 'Закарпатська область'),
(7, 'Zaporizhzhia Oblast', 'Запорізька область'),
(8, 'Ivano-Frankivsk Oblast', 'Івано-Франківська область'),
(9, 'Kyiv Oblast', 'Київська область'),
(10, 'Kirovohrad Oblast', 'Кіровоградська область'),
(11, 'Luhansk Oblast', 'Луганська область'),
(12, 'Lviv Oblast', 'Львівська область'),
(13, 'Mykolaiv Oblast', 'Миколаївська область'),
(14, 'Odessa Oblast', 'Одеська область'),
(15, 'Poltava Oblast', 'Полтавська область'),
(16, 'Rivne Oblast', 'Рівненська область'),
(17, 'Sumy Oblast', 'Сумська область'),
(18, 'Ternopil Oblast', 'Тернопільська область'),
(19, 'Kharkiv Oblast', 'Харківська область'),
(20, 'Kherson Oblast', 'Херсонська область'),
(21, 'Khmelnytskyi Oblast', 'Хмельницька область'),
(22, 'Cherkasy Oblast', 'Черкаська область'),
(23, 'Chernivtsi Oblast', 'Чернівецька область'),
(24, 'Chernihiv Oblast', 'Чернігівська область'),
(25, 'Crimea', 'Крим');
```
or fixture region/activities/categories
``` fixture
python manage.py loaddata ./profiles/fixtures/regions.yaml
python manage.py loaddata ./profiles/fixtures/activities.yaml
python manage.py loaddata ./profiles/fixtures/categories.yaml

```